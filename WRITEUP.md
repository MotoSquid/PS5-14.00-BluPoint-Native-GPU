# Blu-Point on PS5 14.00: a Native GPU Kernel Chain from Pre-Auth DHCPv6 RCE to HEN

*Technical write-up — published 2026-12-28.*

## Abstract

[Blu-Point](https://github.com/Gl0ttis/ps5-blu-point) is a pre-authentication remote-code-execution chain for the PS5 DHCPv6 client in `libSceNet.sprx`. Upstream's full jailbreak chains use the Relapse kernel exploit, which is patched on firmware 14.00; on 14.00 upstream demonstrates userland RCE and a notification PoC.

We extended Blu-Point on retail 14.00 with a **native, host-driven kernel stage**: after the DHCPv6 exploit and TCP ROP pivot, `gpu_native.py` drives the 14.00 GPU / fd-table kernel primitive from inside the hijacked `libSceNet` process. The chain grows and retires fd tables until a donor-page tail marker is found, gains kernel read/write, walks page tables, patches a live JIT/credential path, executes a relocated ELF payload, restores state, and optionally sends kstuff + AniketosHEN 2.1 over TCP 9021.

No WebKit, User's Guide, browser page, or HTTP/DNS host is needed for the exploit entry. The final chain is still experimental and has reliability caveats (below), but it demonstrates a browserless path from network pre-auth RCE to HEN on a retail 14.00 console.

## Background

Blu-Point chains three bugs in `libSceNet.sprx`:

1. an out-of-bounds read in IA_NA option parsing (ASLR/heap leak),
2. a stack buffer overflow in DNS server address processing (9 DNS options overflow a 16-entry buffer), and
3. an unsafe unlink in the NetPool allocator (write-what-where).

The upstream 14.00 exchange (single DHCPv6 dialogue) gives:

- **OOB Advertise** → Request containing leaked heap metadata → `libSceNet` base `N`, buffer/arena location, and KASLR-derived pointers.
- **Exploit Reply** → GOT leak (`memset`/`_close`) → `libSceLibcInternal` (`LC`) and `libkernel` (`LK`) bases.
- **ROP overwrite** → a socket bound on TCP `:9020` accepting the host's ROP loader, giving a TCP-pivot into a controlled ROP context.

Our patches to the upstream chain also handle 14.00 packet details (`2001:db8:9f9f:41ff` OOB IA_ADDR, non-zero padding, alternate receive-slot detection `±0x118`, tail padding to `0x718` for `FreeChunk` coalesce reads). Those are retained in the release patch.

## Why a native kernel stage?

Upstream's full chain on ≤13.60 continues into Relapse. On 14.00 Relapse is patched, so upstream stops at a userland notification. Two options existed:

- port the Blu-Point RCE into a browser page and reuse a WebKit→kernel chain, or
- **stay native**: use the existing libSceNet ROP context to drive the 14.00 GPU kernel stage directly.

The second path avoids WebKit entirely and is a useful second entry point on 14.00. It also exercises the kernel stage outside the WebContent/JS harness.

## Chain architecture

```text
PS5 DHCPv6 Solicit
   │  rogue RA / DHCPv6 responder (host)
   ▼
OOB Advertise → Request (heap leak) → derive N / BUF
   │
   ▼
Exploit Reply → Request (GOT leak) → LC, LK
   │
   ▼
ROP overwrite (Advertise) → timer callback → TCP :9020 pivot
   │  host connects, uploads ROP stages
   ▼
libSceNet ROP context (gpu_native.py, host-driven stages over TCP)
   ├─ R0: arena malloc, /dev/gc open, shm_open, socketpair, /dev/zero,
   │       fixed GPU mappings, PM4 setup, pat, mlock, IOV/graph setup
   ├─ R1…: KASLR slide sample, GPU PM4 DMA copy P → DST (18 MiB)
   ├─ R8/R9/R15: fd-table groom + retire table(s)
   ├─ growth escalation: duplicate zeroFd to boundaries
   │       1024 → 2048 → 4096 → 8192 (retiring old tables)
   │  after each boundary: dump 18 MiB donors, scan for retired-table
   │  tail markers + active target rows (accept strong/weak by chunk count)
   ├─ inject candidate target page → early `fcntl(F_GETFL)` probe;
   │  stop injecting as soon as an active table returns fake marker
   ├─ credR / staticR: prove kernel arbitrary read/write (cred + static tables)
   └─ post phases:
        page-table walk → PTE swap/testwrite/remap_read → VMID patch →
        GPU copy → JIT cred patch → kprep overlap → JIT create/alias/map →
        relocated ELF image (loads=3, rela=140, sym=24) → stub exec →
        `payload_init` → verify/restore targets → close setup fds →
        park ROP thread
   │
   ▼
host auto_send_hen() over TCP 9021
   ├─ kstuff pre-HEN attempt (may fail line 148 before ShellUI ready)
   ├─ AniketosHEN 2.1 bootstrapper (health :5055 → shellui:true)
   ├─ optional ShellUI reset helper if shellui:false
   └─ post-HEN kstuff retries (5 attempts, 3 s gap)
```

### libSceNet-specific adaptations

The kernel stage was originally written for the browser/WebKit harness. Porting it into the root `libSceNet` ROP context required:

- `repair_net_state_compact` in the init stage so the console stays alive after the timer-list/session corruption.
- Dynamic fd boundary probing: fill to fd 4085 (slack for background fd churn), cross fd 8192 to retire the table.
- Skip WebContent-specific base targets; use scanned targets only.
- Filter injection rows by `origFp` (the zeroFd duplicate's `struct file *`) so background/system fds are not overwritten.
- Offline-resolved libkernel symbol addresses for ELF relocation (from 14.00 `libkernel_sys.sprx` exports) and libc offsets from `libSceLibcInternal.sprx`.
- Verify every GPU page-push (`recv_page`, `recv_cmd`, `submit`, `sleep`) before reading back results; a silent EAGAIN otherwise yields a bad page-table address and a later fault.
- Early stop: after injecting each candidate page, issue a `F_GETFL` check; once a page reports the fake marker, stop injecting the rest. One active page provides all 44 contiguous fake fd slots needed by `credR`/`staticR`, reducing exposure from ~45 GPU writes to typically 1–3.

### Growth retry: why not just raise fd limits?

On cold boots the kept donor window often has no usable tail marker for the current fd-table boundary. The original approach tried tail retries, `sysctl`, `vfork` children, and forced fd 8192, but:

- `kern.maxfilesperproc` is rejected pre-exploit because its sysctl node is unapproved (`ENOENT`).
- A `vfork` child gets a fresh fd table, but the inherited `/dev/gc` fd does not map cleanly to the child pid's GC context (`enter_gc_driver(pid,3)` lookup), so GPU submission fails or a freshly opened gc fd hangs.

The final single-boot strategy duplicates `zeroFd` past successive boundaries:

| Boundary | Retired tail chunk count (`chunks`) |
|---:|---:|
| 1024 | 3 |
| 2048 | 6 |
| 4096 | 12 |
| 8192 | 24 |

After each boundary the host dumps the two 9 MiB donors (18 MiB) and scans for retired-tail markers matching that capacity. Older retired tails are filtered by their previous-freelist pointer so an old marker is not reused accidentally. Weak markers (e.g. NULL previous pointer) are accepted when their chunk count matches. This recovered full HEN runs at `grow2048` and `grow4096` where the initial scan missed.

### Negative findings worth reusing

- **PTE-page takeover via shm donors failed.** After freeing both 9 MiB shm donors and mapping 512 MiB anonymous memory (255 × 2 MiB chunks, two 16 KiB pages per chunk), the donor window contained 253 `0xAA` data pages and 256 zero pages but **0 PTE candidates**. On PS5, anon data pages use `VM_FREEPOOL_DEFAULT` (donor pool), while CPU page-table pages allocate from `VM_FREEPOOL_DIRECT`.
- **UMA `struct file` slabs did not reuse donors**, even after 2,000 `shm_open` opens (0 `shmops` pointers in donors). However large fd tables (>64 KiB) did reclaim donors: 3,516 `PAY0/PAY1` rows, 2048/4096 fd-table headers, and a weak retired 1024 tail (`c2:p570`, `chunks=3`). This observation led to the growth-retry design.
- **GPU DMA dump risk:** a grow2048 run reported both GPU submits OK but the host received only 6,143,168 / 18,874,368 bytes before timeout, and the console died. It was not reproduced in successful runs, but splitting/pausing large dumps would be sensible future hardening.

## Reliability and limitations

This is a proof-of-concept on a single retail PS5 (CFI-7119 B01X, 14.00). Observed caveats:

1. **Same-L2 network required.** Rogue Router Advertisement + DHCPv6 responder must be the only such service on the PS5's link. Our reference host used a laptop-hosted WPA2 AP (`FORGE-BLUPOINT`, 5 GHz) with `dnsmasq` DHCPv4-only; a direct Ethernet link also works for the initial RCE. Distribution without a PC/phone/dongle is not solved by this release.
2. **Boot-specific OOB Advertise rejection.** One boot ignored the OOB Advertise (2044 B, fragmented) while accepting standard 90 B and valid padded 2044 B Advertises; changing length to 2048 or Preference=255 did not help; a fresh power cycle restored acceptance. The exact dependency on DHCPv6 heap state is unresolved.
3. **Console can die on failure.** Observed: missing injection report after one target (`0B`), injection crash at target 20, partial donor dump, page24 submit EAGAIN causing a bad page table address. Fresh boot/power cycle is needed.
4. **Network stack left non-standard.** Blu-Point hijacks the `libSceNet` timer callback; Test Internet Connection and network-heavy operations may hang/crash after exploitation. In early native runs the PS5 UI remained stuck on the Test Internet Connection modal; pressing PS/Home or loading HEN worked in later automated runs, but a full power cycle restores normal networking.
5. **HEN/kstuff timing.** Pre-HEN kstuff frequently fails with `core_main.c line 148` (`kmalloc_add_block`, 1 MiB `M_NOWAIT` after 32 retries) before ShellUI is ready. Post-HEN kstuff retries succeed (observed retry 2: `Welcome To Kstuff NG 1.05`, patched SceShellUI, FPKG patch installed). HEN can also report `shellui:false`; the optional `shellui-toolbox.elf` reset helper recovered it on test 15.
6. **Upstream 14.00 chain is userland only.** This release adds the 14.00 kernel/ELF path; it does not replace Relapse on ≤13.60.
7. **Research-grade code.** Host-driven stages are Python-heavy (~200 KB `gpu_native.py`), timing/log-heavy, and validated around one workflow. Treat it as experimental research code.

## Evidence

Selected logs/JSON in `evidence/` (see `SHA256SUMS` for hashes):

- **`evidence/PS5-Blu-Point.mp4`** — demo video supplied by the project owner (H.264/yuv420p transcode for browser/GitHub playback; transcoded from the owner's original HEVC recording).
- **`evidence/PS5-Blu-Point-demo.gif`** — lightweight inline GIF preview (480×284, 8 fps, 48 colors) rendered directly in the README/mobile GitHub view; full-quality MP4 is linked above. Some GitHub mobile views display MP4 blobs as raw bytes; use the [raw MP4 link](https://github.com/MotoSquid/PS5-14.00-BluPoint-Native-GPU/raw/main/evidence/PS5-Blu-Point.mp4) or a browser to play/download it.
- **`2026-12-27-blupoint-native-gpu-growth-full-hen-success.log`** — definitive full run:
  - `grow1024`: no tail; `grow2048`: no tail; `grow4096`: `chunks=12` tail at `c2:p101`, 27 targets;
  - forced setup `kBase=0xffffff801765c000`, `k24=0xffffff801768c000`, `readSafe=True`;
  - one target injected (`c2:p96`, 44/44 rows) → early `hitFd=1024`; `credOk=True`;
  - `staticR` `rets_ok=True`, mask `0xff`, hash `0xffffa87101777000`;
  - all post phases: walk/testwrite/remap_read/VMID/GPU copy/JIT/ELF (`loads=3 rela=140 sym=24`), `payloadout=0`, `verifyOk=True`, 1/1 restored, fds 98..4096 cleaned, ROP parked;
  - auto kstuff pre-HEN failed line 148; HEN live `shellui:true`; post-HEN retry 1 failed, retry 2 succeeded (`Welcome To Kstuff NG 1.05`, patched SceShellUI pid 59, FPKG patch installed).
- **`2026-12-27-blupoint-native-gpu-growth-full-hen-health.json`** — HEN health after that run.
- **`2026-12-27-blupoint-native-gpu-growth-retry-success.log`** — growth recovery at `grow2048` (chunks=6 tail, hit fd 1024, cred/staticR OK).
- **`2026-12-27-blupoint-native-gpu-final-success.log` / `2026-12-27-blupoint-native-gpu-final-health.json`** — repeatable boot-time run (`--native-gpu`, strong tail `c2:p564`, 47 targets restored, payloadout=0, HEN live).
- **`2026-12-27-blupoint-native-gpu-kstuff-live-post-hen.log`** — live post-HEN kstuff success proof.
- **`2026-12-27-blupoint-native-gpu-growth-dump-stall-crash.log`** — partial dump failure evidence.

## Reproduction

Requirements and quick commands are in `README.md`. In short:

- Base: upstream `Gl0ttis/ps5-blu-point` at `87255d23c40d213dd3d157d7add03fa20ce904e9`.
- Apply `patches/blupoint-14.00-native-gpu-v1.patch`.
- Place `payloads/probe757_payload.elf` (stock `elfldr-v0.28.elf`, SHA-256 `66968bae...`) beside `gpu_native.py`.
- Run on a dedicated L2 interface with raw-socket privileges:

```bash
python3 -u exploit.py --iface <iface> --firmware 14.00 --target-ip auto \
  --native-gpu-growth --ra-interval 1 --attempts 600
```

- Optional auto-HEN: mount artifacts at `/artifacts/kstuff/...` and `/artifacts/aniketoshen-1400/...`.
- Trigger Test Internet Connection (or allow boot/login to trigger) and watch for the markers in `README.md`.

## Credits and licensing

Original additions in this release (the 14.00 native GPU chain, growth retry, adaptations, docs) are released under **GPL-3.0-or-later** (`LICENSE`).

Upstream `ps5-blu-point` is by **Gl0ttis**; its README states it is released for educational and research purposes but carries no explicit license file — our patch is a derivative that should be redistributed with upstream attribution, and upstream licensing should be confirmed with the author for future redistribution. Runtime payloads (`elfldr-v0.28.elf`, kstuff-ng, AniketosHEN 2.1, shellui-toolbox) are third-party works with their own licenses; see `THIRD_PARTY_NOTICES.md`. This write-up is not legal advice.
