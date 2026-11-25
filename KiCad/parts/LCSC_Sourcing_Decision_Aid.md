# StepScreen LCSC / JLCPCB sourcing decision aid

Seeded from `StepScreen_v1-2.kicad_sch` (schematic fields + MCP population status). Authoritative tracking lives in `lcsc_manifest.csv`.

Custom CAD (connectors, modules, battery, crystals, etc.) is vendored under `StepScreen_v1-2/libs/stepscreen.*` — not `0_NeurotechHub` / `FED4` / `USER`.

**Fab policy:** JLCPCB PCBA from **LCSC** where stocked. **DNP** items are omitted from SMT and need a **DigiKey** (or other) kit PN — see `digikey_pn`.

**Passives** are Device-lib groups in the manifest (`import_scope=passive`); not easyeda2kicad-imported.

Stock figures from `scripts/stock_report.py` (refresh periodically).

## Specialized (non-passive)

| Ref | Function | MPN / value | Package | LCSC | DigiKey | JLC stock | Status |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| BT1 | CR1220 holder | 1056 | BAT_1056-CR1220 | C238068 | 36-1056-ND | 1759 | fitted |
| D1 | Opto emitter (pair w/ Q1) | LED | — | — | OPB100-EZ | — | **locked_dnp** |
| D2 | Status LED | LED | 0805 | C2297 | — | ~2.9M | fitted |
| D3 | Status LED | LED | 0805 | C2296 | — | ~434k | fitted |
| D4, D6 | Schottky 40V 3A | SS34 | SMA | C432300 | 5399-SS34CT-ND | ~47k | fitted |
| D5, D8 | Schottky 40V 1A | SS14 | SMA | C437199 | SS14CT-ND | ~222k | fitted |
| D7 | TVS 13V | SMAJ13A | SMA | C10764 | SMAJ13ALFCT-ND | 3317 | fitted |
| J1 | Barrel jack 2.1 mm | 54-00166 | Tensility | — | 839-54-00166-ND | — | **digikey_only** |
| J2, J3, J9 | 1×02 header | Conn_01x02 | 2.54 mm | C19190475 | — | 7939 | fitted |
| J4 | Terminal block 1×04 | Conn_01x04 | Phoenix MPT | C3816889 | 277-1275-ND | 1716 | fitted |
| J5 | microSD | MicroSD-MSD-1-A | MSD-1-A | C91145 | 2223-MSD-1-ACT-ND | ~119k | fitted |
| J7 | 1×03 header | Conn_01x03 | 2.54 mm | C706866 | — | 1452 | fitted |
| J8 | 1×05 header | Conn_01x05 | 2.54 mm vert | — | — | — | **locked_dnp** (need DK) |
| J10 | STEMMA QT | Conn_01x04_Socket | SM04B-SRSS | C160404 | 455-SM04B-SRSS-TBCT-ND | ~43k | fitted |
| J11 | USB-C receptacle | TYPE-C-31-M-12 | HRO | C165948 | 2073-USB4105-GF-ACT-ND | ~437k | fitted |
| Q1 | Phototransistor (pair w/ D1) | BPW40 | 5 mm THT | — | OPB100-SZ | — | **locked_dnp** |
| Q3 | N-FET | AO3400A | SOT-23 | C20917 | 785-1000-1-ND | ~1.4M | fitted |
| S1 | Tall pushbutton | SW_TallPushbuttonSPST | custom | C223761 | 2223-TS02-66-130-BK-100-SCR-D-ND | 554 | fitted |
| U1 | Stepper driver module | TMC2209 SilentStepStick | module | — | — | — | **pending_sourcing** |
| U2 | OLED + EC11 module | 1.3″ OLED + encoder | module | — | — | — | **locked_dnp** (need DK) |
| U3 | RTC | PCF8523T | SOIC-8 | C2651516 | 568-5306-1-ND | ~56k | fitted |
| U4 | USB ESD | **TPD2E2U06DCKR-TP** | SOT-323 | **C5350871** | 296-TPD2E2U06DCKRCT-ND (TI backup) | ~37k | **fitted** (replaces C1855726 @ 0 stock) |
| U5 | MCU | ATSAMD21G18A-M | QFN-48 | C966903 | ATSAMD21G18A-MU-ND | 4187 | fitted |
| U6 | 3.3 V buck (adj., R21/R22 divider) | SCT2332TVBR | TSOT-23-6 | C509069 | — | ~9.8k | fitted (replaces AP63203, was 0 stock) |
| U8 | Quad buffer | SN74ACT125PWR | TSSOP-14 | — | 296-SN74ACT125PWRCT-ND | — | **locked_dnp** |
| U9 | 5 V LDO | MCP1792T-5002H/DB | SOT-223 | — | MCP1792T-5002H/DBCT-ND | — | **locked_dnp** |
| X3 | JST SH / STEMMA | JSTPH | BM04B-SRSS | C160390 | — | 5 | **locked_dnp** (need DK) |
| Y1, Y2 | 32.768 kHz crystal | 32.768 | ECS 7×3.4 | C94674 | XC2126CT-ND | 4573 | fitted |

## Attention list

1. **U6** swapped to SCT2332 (C509069, in stock). **L1** retuned to 6.8 µH CENKER CKCS6045 (C354631) for 400 kHz; PCB footprint/3D model still Bourns SRN6028 (4.5 mm real height). **U4** resolved → **C5350871**.
2. **U1** — fitted module with no LCSC/DigiKey PN yet.
3. **DNP DigiKey kit:** U8, U9, D1/Q1 (OPB100 pair fields), plus U2 / J8 / X3 still missing DigiKey PNs.
4. **DNP passives:** C20/C21 (no LCSC), C22, R18 — confirm intentional.

## Status vocabulary

| Status | Meaning |
| --- | --- |
| `fitted` | On schematic for JLC SMT; has LCSC |
| `digikey_only` | Fitted; DigiKey PN only (no LCSC) |
| `locked_dnp` | DNP; DigiKey / hand-place when needed |
| `pending_sourcing` | Fitted; no LCSC or DigiKey yet |
| `pending_import` | Has `lcsc_id`; waiting for `pull_parts.py` into `libs/stepscreen` |
| `skip_import` | Passives / jumpers / mechanical — no easyeda2kicad pull |

## Commands

```bash
python3 KiCad/scripts/search_jlc.py <keyword>
python3 KiCad/scripts/stock_report.py --write
python3 KiCad/scripts/pull_parts.py --dry-run
```
