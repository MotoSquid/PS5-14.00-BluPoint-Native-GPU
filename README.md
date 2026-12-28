# Blu-Point 14.00 — Native GPU Kernel Chain

**Experimental proof-of-concept: pre-auth DHCPv6 RCE → browserless native kernel exploit → kstuff/AniketosHEN on retail PS5 14.00.**

This release extends [Gl0ttis/ps5-blu-point](https://github.com/Gl0ttis/ps5-blu-point) with a 14.00 kernel stage that runs directly inside the hijacked `libSceNet` process, without WebKit, User's Guide, or a browser. It is a technical research release — not a polished consumer jailbreak.

See [`WRITEUP.md`](WRITEUP.md) for the full technical narrative, [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for attribution/licensing, and [`RELEASE_CHECKLIST.md`](RELEASE_CHECKLIST.md) for release follow-up notes.

## Demo

![Blu-Point native GPU chain demo](evidence/PS5-Blu-Point-demo.gif)

Full-quality MP4: [`evidence/PS5-Blu-Point.mp4`](evidence/PS5-Blu-Point.mp4) · [raw MP4 link](https://github.com/MotoSquid/PS5-14.00-BluPoint-Native-GPU/raw/main/evidence/PS5-Blu-Point.mp4)

## Status

- **Target:** retail PS5 CFI-7119 B01X, firmware **14.00** only (one console used for validation).
- **Upstream project base:** `Gl0ttis/ps5-blu-point` commit `87255d23c40d213dd3d157d7add03fa20ce904e9`.
- **Result:** OOB/GOT leak → TCP `:9020` ROP pivot → native GPU/fd-table growth stage → kernel R/W → ELF payload → auto-sent kstuff + AniketosHEN 2.1 (`HEN_LIVE shellui:true`).
- **State:** experimental; failure modes can leave the console dead until power cycle.
- **Repository:** [MotoSquid/PS5-14.00-BluPoint-Native-GPU](https://github.com/MotoSquid/PS5-14.00-BluPoint-Native-GPU) (public, published 2026-12-28).
- **License:** original additions in this release are **GPL-3.0-or-later** (see `LICENSE`). Upstream `ps5-blu-point` has no explicit license file; see notices.

## What's in the box

```text
README.md                  this file
WRITEUP.md                 technical write-up
LICENSE                    GPL-3.0 text (original additions)
THIRD_PARTY_NOTICES.md     upstream, payload and attribution notes
licenses/                  third-party license texts, credits and shellui helper source
RELEASE_CHECKLIST.md       release checklist / follow-up notes
patches/
  blupoint-14.00-native-gpu-v1.patch   diff vs upstream `87255d2` (+ new gpu_native.py)
payloads/
  probe757_payload.elf     stock elfldr-v0.28.elf loaded by the native ELF stage
evidence/
  PS5-Blu-Point.mp4        demo video (H.264 transcode for GitHub playback)
  PS5-Blu-Point-demo.gif   lightweight inline GIF preview (480x284, 8 fps, 48 colors)
  ...                      selected logs and HEN health JSONs
SHA256SUMS                 hashes of release files
```

The patch modifies `exploit.py`, `poc.py`, `offsets.py`, `rop.py`, and adds `gpu_native.py` (4,265 lines). The rest of the upstream tree is unchanged.

## Requirements

- Retail PS5 on **14.00**.
- Linux host or headless device with:
  - Python 3 (stdlib only for this chain),
  - root/raw-socket privileges (`CAP_NET_RAW`, UDP 547/546; our tests ran in a privileged container),
  - a dedicated Layer-2 network / Wi-Fi AP shared with the PS5, with **no competing DHCPv6 or Router Advertisement server** (DHCPv4-only dnsmasq is fine; an ISP router sending its own RAs/DHCPv6 on the same segment is not).
- HEN artifacts mounted at `/artifacts` if you want auto-HEN (optional for the exploit itself):
  - `/artifacts/kstuff/kstuff-ng-14.00-notf-fpkgp2-p3.elf`
  - `/artifacts/aniketoshen-1400/bootstrapper.elf`
  - `/artifacts/shellui-reset/shellui-toolbox.elf` (optional ShellUI recovery helper)
  - These are third-party artifacts and are **not** bundled in this release; see `THIRD_PARTY_NOTICES.md`.

## Apply and run

```bash
# 1. Clone upstream at the exact base
git clone https://github.com/Gl0ttis/ps5-blu-point.git
cd ps5-blu-point
git checkout 87255d23c40d213dd3d157d7add03fa20ce904e9

# 2. Apply this release patch
git apply /path/to/blupoint-14.00-native-gpu-v1.patch

# 3. Keep the ELF loader beside the Python files
cp /path/to/probe757_payload.elf ./probe757_payload.elf

# 4. Put the PS5 on the host's Layer-2 AP (or direct Ethernet), then run
sudo python3 -u exploit.py \
  --iface <ps5-facing-iface> --firmware 14.00 --target-ip auto \
  --native-gpu-growth --ra-interval 1 --attempts 600

# 5. Trigger "Test Internet Connection" on the PS5 (or wait for boot/login trigger)
```

For a persistent watcher, mount the HEN artifacts at `/artifacts` and rerun the same command in a loop after every exit. The working research watcher used a privileged container and local paths; adapt it for your own host.

Expected success markers in the log include:

```text
grow4096: found chunks=12 tail ...
grow4096: ARW SUCCESS hitFd=1024 credOk=True staticRetsOk=True
post phases end: phase=done verifyOk=True jxOk=True entryOut=0 rootFinal=True
payloadout=0x0 (0) entryOk=True
verifyOk=True
[AUTO-HEN] HEN_LIVE shellui:true ...
```

## Known limitations (read before running)

- **Same-L2 network required.** The PS5 must send DHCPv6 Solicit/RA traffic to this host/AP. There must be no other DHCPv6 or Router Advertisement server on that segment.
- **Network stack is left non-standard.** Blu-Point hijacks a `libSceNet` timer callback; after exploitation, "Test Internet Connection" and network-heavy operations may hang or crash. A full power cycle restores normal networking.
- **Failures can kill the boot.** Observed during development: boot-specific OOB Advertise rejection, injection report missing, partial 18 MiB donor dump followed by console death, and kstuff pre-HEN failure (`core_main.c line 148`). Fresh power cycles are required between attempts if dead.
- **kstuff/HEN timing.** Pre-HEN kstuff often fails before ShellUI is ready; `auto_send_hen()` retries kstuff after HEN is live (up to 5 attempts with 3 s gap) and can invoke the optional ShellUI reset helper.
- **One console.** Only one retail 14.00 console was used. Other consoles/firmwares may behave differently.

## Evidence

Selected evidence is in `evidence/`; hashes are in `SHA256SUMS`:

- [`PS5-Blu-Point.mp4`](evidence/PS5-Blu-Point.mp4) — demo video (owner-supplied; transcoded to H.264/yuv420p for GitHub playback).
  - [`PS5-Blu-Point-demo.gif`](evidence/PS5-Blu-Point-demo.gif) — lightweight 480×284 GIF preview for inline/mobile viewing; full-quality MP4 above.
  - If the GitHub mobile app shows raw binary text for the MP4, use the raw link: **[Watch the demo video (raw MP4)](https://github.com/MotoSquid/PS5-14.00-BluPoint-Native-GPU/raw/main/evidence/PS5-Blu-Point.mp4)** or open it in a browser.
- `2026-12-27-blupoint-native-gpu-growth-full-hen-success.log` — full growth escalation at `grow4096` → kernel R/W → ELF → HEN → post-HEN kstuff success.
- `2026-12-27-blupoint-native-gpu-growth-full-hen-health.json` — live HEN health (`shellui:true`).
- `2026-12-27-blupoint-native-gpu-growth-retry-success.log` — growth retry recovering at `grow2048`.
- `2026-12-27-blupoint-native-gpu-final-success.log` / `2026-12-27-blupoint-native-gpu-final-health.json` — repeatable boot-time run.
- `2026-12-27-blupoint-native-gpu-kstuff-live-post-hen.log` — kstuff loaded live after HEN.
- `2026-12-27-blupoint-native-gpu-growth-dump-stall-crash.log` — partial DST dump failure evidence.

## Related work

- [Gl0ttis/ps5-blu-point](https://github.com/Gl0ttis/ps5-blu-point) — upstream Blu-Point DHCPv6 pre-auth RCE and base offsets.
- [Andrew-dll/ps5-blu-point](https://github.com/Andrew-dll/ps5-blu-point) — fork focused on 8.00–13.60 Relapse with speed tuning, an always-on Linux watcher daemon (`linux/ps5blu-daemon.sh`, `--always-on`/`--hen`), OpenWrt LuCI plugin, and Windows one-click executable. Useful for the classic Relapse entry; this 14.00 native-GPU release uses its own loop watcher and auto-HEN path.

## Credits

- **Gl0ttis / ps5-blu-point** — DHCPv6 pre-auth RCE, upstream exploit and 14.00 offsets.
- **Kraken / probe757** — 14.00 GPU/fd-table kernel-stage design and offsets; `probe757_payload.elf` is stock `elfldr-v0.28.elf` bundled with Kraken.
- **Andrew-dll / ps5-blu-point, AniketosHEN, and ps5-payload-dev/elfldr, mja00/kstuff-ng, ShellUI toolbox** authors — related Blu-Point watcher/packaging and runtime payloads.
- See `THIRD_PARTY_NOTICES.md` for full attribution and license notes.
