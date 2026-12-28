# Third-party notices and credits

This release is a derivative/extension of third-party PS5 research. The original additions in this release are licensed **GPL-3.0-or-later** (see `LICENSE`), but the upstream and runtime components retain their own attribution/license terms.

## Upstream exploit

- **Gl0ttis / ps5-blu-point** — https://github.com/Gl0ttis/ps5-blu-point
  - Base commit: `87255d23c40d213dd3d157d7add03fa20ce904e9`
  - Provides the DHCPv6 pre-auth RCE chain (`libSceNet.sprx`), 14.00 userland offsets, `exploit.py`, `poc.py`, `offsets.py`, `rop.py`, and upstream README/credits.
  - Upstream README license section says: “This project is released for educational and research purposes. Use responsibly.” No explicit `LICENSE` file was present in the base clone. Confirm upstream licensing/permission before formal redistribution of upstream-derived code.

## Kernel stage / Kraken lineage

- **PS5 Kraken / Inkjet / probe757 research** (MotoSquid and contributors)
  - The 14.00 GPU/PTE/fd-table kernel stage, offsets, and `probe757_payload.elf` originate from the Kraken/probe757 work.
  - `probe757_payload.elf` is stock **elfldr-v0.28.elf** (394,568 bytes), from the ps5-payload-dev/elfldr lineage.
  - Kraken repository code is MIT-licensed where applicable; preserve notices if reusing that code.

## Runtime payloads and included licenses

All third-party license texts and source notices are included under `licenses/`:

- **elfldr-v0.28.elf** (`payloads/probe757_payload.elf`) — ps5-payload-dev/elfldr lineage, **GPL-3.0-or-later**; license: `licenses/elfldr-LICENSE`; source: https://github.com/ps5-payload-dev/elfldr
- **kstuff-ng** (`kstuff-ng-14.00-notf-fpkgp2-p3.elf`) — mja00/kstuff-ng lineage, **GPL-3.0**; license: `licenses/kstuff-ng-LICENSE`; credits: EchoStretch, Drakmor, Pharaoh2k, ArkSama, Fuuko, mja00.
- **AniketosHEN 2.1** (`bootstrapper.elf`) — AniketosHEN authors, **GPL-3.0**; license: `licenses/aniketoshen-LICENSE`; upstream: https://github.com/Andrew-dll/AniketosHEN_2.0
- **ShellUI toolbox helper** (`shellui-toolbox.elf`) — optional ShellUI reset/reinject helper from the Kraken artifacts; source included as `licenses/shellui-toolbox.c`.
- **Kraken/probe757** — MIT where applicable; see README/CREDITS there.

## Evidence

- Logs and health JSONs under `evidence/` are FORGE local test evidence from a retail PS5 14.00 (CFI-7119 B01X).

## License notes for this staging draft

- Original additions: **GPL-3.0-or-later** (`LICENSE`).
- Before public release:
  1. confirm upstream `ps5-blu-point` licensing/permission and whether the upstream author wants a different license or attribution;
  2. confirm whether a source archive or written offer is needed for the redistributed GPL ELF (`probe757_payload.elf`/elfldr); the GPL-3.0 texts for elfldr, kstuff-ng and AniketosHEN are included under `licenses/`;
  3. preserve Kraken/MIT notices where code is derived from Kraken; `licenses/shellui-toolbox.c` is included for the optional helper.
