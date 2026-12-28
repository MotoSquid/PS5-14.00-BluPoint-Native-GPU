# Third-party licenses and credits

This directory carries the license texts and source/credit notices for the third-party components referenced or bundled by this release.

| Component | Used as | License | Attribution / source |
|---|---|---|---|
| **elfldr-v0.28.elf** (`payloads/probe757_payload.elf`) | ELF loader executed by the native chain | GPL-3.0-or-later (`elfldr-LICENSE`) | ps5-payload-dev / elfldr — https://github.com/ps5-payload-dev/elfldr (John Törnblom and contributors) |
| **kstuff-ng** (`kstuff-ng-14.00-notf-fpkgp2-p3.elf`) | Optional runtime artifact sent to TCP 9021 | GPL-3.0 (`kstuff-ng-LICENSE`) | EchoStretch, Drakmor, Pharaoh2k, ArkSama, Fuuko; mja00 `feat/14.00-no-tf` branch — https://github.com/mja00/kstuff-ng |
| **AniketosHEN 2.1** (`bootstrapper.elf`) | Optional runtime artifact sent to TCP 9021 | GPL-3.0 (`aniketoshen-LICENSE`) | AniketosHEN authors; 14.00 port/rebuild from Andrew-dll/AniketosHEN_2.0 — https://github.com/Andrew-dll/AniketosHEN_2.0 |
| **shellui-toolbox** (`shellui-toolbox.elf`) | Optional ShellUI reset/reinject helper | No separate license file in Kraken artifacts; source included (`shellui-toolbox.c`) | Kraken / Inkjet project; source included here for reference |
| **ps5-blu-point** | Upstream DHCPv6 exploit base | No explicit `LICENSE` file in base commit; README says educational/research purposes | Gl0ttis — https://github.com/Gl0ttis/ps5-blu-point |
| **Kraken / probe757** | 14.00 kernel stage lineage and offsets | MIT where applicable | MotoSquid and Kraken contributors — https://github.com/MotoSquid/PS5-Kraken-Jailbreak |

The license texts in this directory apply to their respective third-party components. The original additions in this release are licensed GPL-3.0-or-later (see `../LICENSE`). `../THIRD_PARTY_NOTICES.md` contains the longer notice.
