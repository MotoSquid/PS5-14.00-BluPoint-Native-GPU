# Release checklist — Blu-Point 14.00 native GPU chain

This is the public release repository: **`MotoSquid/PS5-14.00-BluPoint-Native-GPU`**, published 2026-12-28. Remaining items below are follow-ups/known caveats, not publication blockers.

## Decided

- [x] Publication shape: technical write-up + patch/repo tree + evidence.
- [x] License choice for original additions: **GPL-3.0-or-later**.
- [x] Target firmware/hardware stated clearly: retail PS5 CFI-7119 B01X, 14.00, single console.
- [x] Patch generated against upstream `Gl0ttis/ps5-blu-point` commit `87255d23c40d213dd3d157d7add03fa20ce904e9` (+ new `gpu_native.py`).
- [x] Selected evidence logs/health JSONs copied and hashed.

## Release follow-ups

- [ ] **Upstream license/permission:** upstream has no explicit `LICENSE` file (README says educational/research purposes). Confirm with Gl0ttis for future redistribution or clearly retain the derivative/upstream-status caveat; consider asking upstream to add a license.
- [ ] **Payload license compliance:** `probe757_payload.elf` is stock `elfldr-v0.28.elf` (GPL-3.0-or-later); its license, kstuff-ng and AniketosHEN GPL-3.0 texts, and shellui-toolbox source are included under `licenses/`. Confirm whether a source archive or written offer is needed for the redistributed ELF; kstuff/HEN binaries are not bundled in this archive.
- [ ] **Code cleanup/review:** remove or keep debug-only modes intentionally (`--native-gpu-smoke`, `--native-gpu-uma`, `--native-gpu-pte`, etc.), confirm no private/local paths or expired credentials in released files. The patch currently contains the full research code (including experimental modes).
- [x] **Reproduce from clean clone:** patch applied to a fresh upstream checkout; `python3 -m py_compile` and `--help` verified before publication. No exploit logic changed for release prep.
- [ ] **Console re-test (owner):** recommended for announcement/follow-up: fresh boot, `--native-gpu-growth`, record full growth → HEN run and health JSON. No exploit logic was changed for release prep.
- [x] Release location/repo name: public GitHub repo `MotoSquid/PS5-14.00-BluPoint-Native-GPU` (published 2026-12-28).
- [x] **Attribution wording:** names/links reviewed in `WRITEUP.md`/`README.md`/`THIRD_PARTY_NOTICES.md` and `licenses/` (Gl0ttis, Kraken/probe757, elfldr, kstuff-ng, AniketosHEN, shellui-toolbox).
- [x] **Screenshots/video:** demo video (`PS5-Blu-Point.mp4`) and inline GIF (`PS5-Blu-Point-demo.gif`) included under `evidence/`.
- [x] **Claim wording:** kept “experimental proof-of-concept”; no claim of a polished public jailbreak or general 14.10+ support.
- [ ] **Post-release home:** if hosted on a VPS, link static VPS-hosted write-up/README; no exploit-hosting service required for this chain (unlike WebKit/DNS entries).

## Known open technical items (not blockers for research release)

- Boot-specific OOB Advertise rejection on one boot; unresolved cause.
- Partial 18 MiB donor dump crash at grow2048 (one occurrence); consider splitting/pausing large writes.
- Missing injection report (`0B`) / console death after failed injection; retry hardening.
- Network stack remains non-standard after exploit; post-exploit Test Internet Connection/PSN may hang until power cycle.
- UI modal handling after native chain (PS/Home / ShellUI reset / HEN flow).
- Dynamic `kern.maxfilesperproc` unavailable; vfork child GC context limitation; growth retry is current workaround.
- No automated no-PC packaging in this release (phone/dongle/Linux appliance remains follow-up).
