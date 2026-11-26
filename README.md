# StepScreen Hardware

KiCad design files, sourcing manifests, and JLCPCB production exports for **StepScreen** — Neurotech Hub’s compact instrument controller (OLED + encoder UI, stepper motion, microSD, lab I/O).

Firmware and Arduino API live in a separate repo:

**[StepScreen-Arduino](https://github.com/Neurotech-Hub/StepScreen-Arduino)** — library, pin maps, and example apps (syringe pump, treadmill, UI). In the Arduino IDE, select **Adafruit Feather M0** (ATSAMD21G18 @ 48 MHz, 3.3 V).

## Board summary

| Item | Detail |
| --- | --- |
| MCU | ATSAMD21G18A-M (QFN-48) |
| Power | Barrel / USB-C in → SCT2332 3.3 V buck |
| Motion | TMC2209 SilentStepStick module |
| UI | 1.3″ OLED + EC11 encoder module |
| Storage / time | microSD, PCF8523 RTC |
| I/O | STEMMA QT, headers, beam / AUX / EXT LED, CR1220 backup |

## Repository layout

```text
KiCad/
├── StepScreen_v1-2/          # Active design (schematic, PCB, libs, production/)
├── StepScreen_v1-1/          # Archive of the shipped board (self-contained libs)
├── parts/                    # lcsc_manifest.csv + sourcing decision aid
├── scripts/                  # JLCPCB search / import / stock helpers
└── AGENTS.md                 # Rules for AI schematic work (PCB is human-owned)
```

- **Active project:** `KiCad/StepScreen_v1-2/`
- **Archive:** `KiCad/StepScreen_v1-1/` (same vendored `stepscreen` libs; do not treat as the working design)
- **Fab exports:** `KiCad/StepScreen_v1-2/production/` (BOM, positions, zip)

Custom symbols/footprints/3D models are vendored under each project’s `libs/stepscreen.*` (no dependency on global `0_NeurotechHub` / `USER` / `FED4`).

## Manufacturing

Target fab is **JLCPCB PCBA** with **LCSC**-stocked parts. A few items stay **DNP** and need DigiKey (or other) kit PNs — see:

- [`KiCad/parts/lcsc_manifest.csv`](KiCad/parts/lcsc_manifest.csv)
- [`KiCad/parts/LCSC_Sourcing_Decision_Aid.md`](KiCad/parts/LCSC_Sourcing_Decision_Aid.md)

Helpers (from repo root; Homebrew Python 3.11 if that’s where `easyeda2kicad` is installed):

```bash
python3 KiCad/scripts/search_jlc.py <MPN-or-keyword>
python3 KiCad/scripts/stock_report.py --write
python3 KiCad/scripts/pull_parts.py --dry-run
```

## Related

| Repo | Role |
| --- | --- |
| [StepScreen-Arduino](https://github.com/Neurotech-Hub/StepScreen-Arduino) | Firmware library, pins, examples |
| This repo | Schematics, PCB, BOM, fab package |

Open `KiCad/StepScreen_v1-2/StepScreen_v1-2.kicad_pro` in **KiCad 10** (IPC/API enabled if using the project MCP tooling).
