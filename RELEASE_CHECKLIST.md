# Release checklist — Blu-Point 14.00 native GPU chain

This is the staged preview repository: **`MotoSquid/PS5-14.00-BluPoint-Native-GPU`**, created as a **private** GitHub repo for owner review. It is not announced or public yet; flip its visibility when the owner approves.

## Decided

- [x] Publication shape: technical write-up + patch/repo tree + evidence.
- [x] License choice for original additions: **GPL-3.0-or-later**.
- [x] Target firmware/hardware stated clearly: retail PS5 CFI-7119 B01X, 14.00, single console.
- [x] Patch generated against upstream `Gl0ttis/ps5-blu-point` commit `87255d23c40d213dd3d157d7add03fa20ce904e9` (+ new `gpu_native.py`).
- [x] Selected evidence logs/health JSONs copied and hashed.

## Before public release

- [ ] **Upstream license/permission:** upstream has no explicit `LICENSE` file (README says educational/research purposes). Confirm with Gl0ttis or clearly state the derivative/upstream-status caveat; consider asking upstream to add a license.
- [ ] **Payload license compliance:** `probe757_payload.elf` is stock `elfldr-v0.28.elf` (GPL-3.0-or-later); its license, kstuff-ng and AniketosHEN GPL-3.0 texts, and shellui-toolbox source are now included under `licenses/`. Confirm whether a source archive or written offer is needed for the redistributed ELF; kstuff/HEN binaries are not bundled in this archive.
- [ ] **Code cleanup/review:** remove or keep debug-only modes intentionally (`--native-gpu-smoke`, `--native-gpu-uma`, `--native-gpu-pte`, etc.), confirm no private/local paths or expired credentials in released files. The patch currently contains the full research code (including experimental modes).
- [ ] **Reproduce from clean clone:** apply patch to a fresh upstream checkout, verify `python3 -m py_compile` and `--help`; no console test was performed for this publication draft.
- [ ] **Console re-test (owner):** recommended before announcement: fresh boot, `--native-gpu-growth`, record full growth → HEN run and health JSON. No exploit logic was changed for publication staging.
- [x] Release location/repo name: private GitHub preview `MotoSquid/PS5-14.00-BluPoint-Native-GPU` (make public only after owner review).
- [ ] **Attribution wording:** confirm names/links in `WRITEUP.md`/`README.md`/`THIRD_PARTY_NOTICES.md` (Gl0ttis, Kraken/probe757, elfldr, kstuff-ng, AniketosHEN, shellui-toolbox).
- [ ] **Screenshots/video (optional):** add a short demo clip or photo of HEN notification/Toolbox for the write-up, if available.
- [ ] **Claim wording:** keep “experimental proof-of-concept”; avoid claiming a polished public jailbreak or general 14.10+ support.
- [ ] **Post-release home:** if hosted on a VPS, link static VPS-hosted write-up/README; no exploit-hosting service required for this chain (unlike WebKit/DNS entries).

## Known open technical items (not blockers for research release)

- Boot-specific OOB Advertise rejection on one boot; unresolved cause.
- Partial 18 MiB donor dump crash at grow2048 (one occurrence); consider splitting/pausing large writes.
- Missing injection report (`0B`) / console death after failed injection; retry hardening.
- Network stack remains non-standard after exploit; post-exploit Test Internet Connection/PSN may hang until power cycle.
- UI modal handling after native chain (PS/Home / ShellUI reset / HEN flow).
- Dynamic `kern.maxfilesperproc` unavailable; vfork child GC context limitation; growth retry is current workaround.
- No automated no-PC packaging in this release (phone/dongle/Linux appliance remains follow-up).
