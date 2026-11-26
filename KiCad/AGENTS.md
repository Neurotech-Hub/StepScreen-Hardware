# KiCad agents — StepScreen hardware

Guidelines for AI agents working under `KiCad/` in this hardware-only repo.

## Scope

- **In scope:** schematic authoring and review (symbols, nets, power, hierarchical sheets, ERC, BOM fields, LCSC library import, DigiKey DNP notes).
- **Out of scope for AI:** PCB component placement, routing, copper pours, length tuning, and manufacturing release. The human owns layout and fab handoff.
- **Fab target:** JLCPCB PCBA stocking **LCSC** parts. A small set of **DNP** items need **DigiKey** MPNs for hand-place / kitting — record those in `parts/lcsc_manifest.csv` (`digikey_pn` + notes).

## Active project

| Item | Path |
|------|------|
| Project | `KiCad/StepScreen_v1-2/` |
| Schematic / PCB | `StepScreen_v1-2.kicad_sch` / `StepScreen_v1-2.kicad_pcb` |
| Project libs | `StepScreen_v1-2/libs/stepscreen.{kicad_sym,pretty,3dshapes}` (LCSC imports + vendored custom CAD) |
| Project lib tables | `StepScreen_v1-2/{sym,fp}-lib-table` → `${KIPRJMOD}/libs/stepscreen…` |
| LCSC / DigiKey manifest | `parts/lcsc_manifest.csv` |
| Sourcing decisions | `parts/LCSC_Sourcing_Decision_Aid.md` |

KiCad **10** with the **IPC / API server** enabled is assumed (user-owned). Prefer MCP tools over hand-editing `.kicad_sch` / `.kicad_pcb` S-expressions when the MCP server is connected.

If `StepScreen_v1-2.kicad_pro` is empty/`{}`, open the project in KiCad once and **Save** so project settings (and API project binding) are written properly.

## Tooling

### easyeda2kicad (LCSC → KiCad libs)

Installed on this machine as `easyeda2kicad`. Pulls symbol + footprint + 3D from LCSC/EasyEDA into the project lib:

```bash
easyeda2kicad --full --lcsc_id C3664478 \
  --output KiCad/StepScreen_v1-2/libs/stepscreen \
  --project-relative --use-cache
```

Helpers (from repo root):

```bash
python3 KiCad/scripts/search_jlc.py <MPN-or-keyword>
python3 KiCad/scripts/pull_parts.py          # pulls pending_import / failed rows with lcsc_id
python3 KiCad/scripts/pull_parts.py --dry-run
python3 KiCad/scripts/stock_report.py --write
```

**Rules for imports**

1. Prefer exact MPN + package match for design intent.
2. Record the chosen `C######` in `parts/lcsc_manifest.csv` with notes (stock, package caveats). For DNP DigiKey-only parts, leave `lcsc_id` empty and fill `digikey_pn`.
3. Always double-check pin order and footprint against the datasheet; EasyEDA conversions are not guaranteed correct.
4. **Passives are not imported** via easyeda2kicad (resistors, caps, ferrites, matching L/C). Use KiCad Device libraries; pick JLCPCB Basic parts at fab time. Crystals, LEDs, connectors, switches, displays, and ICs *are* specialized imports.
5. Do not commit `.easyeda_cache/` (local API cache).
6. EasyEDA rate-limits batches (HTTP 403). Pull in small groups with `pull_parts.py --sleep 3`; retry `pending_import` rows later.
7. Use `scripts/stock_report.py` (and JLCPCB search) before locking alts.

### kicad-mcp-pro (schematic-only MCP)

Upstream: [oaslananka/kicad-mcp-pro](https://github.com/oaslananka/kicad-mcp-pro).

**Fit for StepScreen:** schematic inspect/edit, ERC, BOM/sourcing, and read-only review. **Do not** use PCB placement or routing tools here. Profile is `schematic_authoring` (see `.cursor/mcp.json`).

| Variable | StepScreen value | Why |
|----------|------------------|-----|
| `KICAD_MCP_PROJECT_DIR` | absolute path to `KiCad/StepScreen_v1-2` | Persistent project |
| `KICAD_MCP_PROFILE` | `schematic_authoring` | Schematic-focused tool surface |
| `KICAD_MCP_OPERATING_MODE` | `write` when editing; switch to `readonly` for review-only sessions | Risk gate |

Safe loop: **inspect → plan → (human OK) → apply → ERC / schematic preview → summarize**. Never claim fab readiness without human layout + DRC + DFM.

CLI: `uv` / `kicad-mcp-pro` on `PATH`. Run `kicad-mcp-pro doctor` after KiCad path or MCP config changes. Open the schematic in KiCad with the API enabled when live IPC tools are needed.

## Schematic workflow for agents

1. Confirm project path and that `stepscreen` symbol/footprint libs are on the project library tables.
2. Use `lcsc_manifest.csv` for part identity; do not rename nets that firmware already depends on without an explicit change request.
3. For new parts: search JLCPCB → pick LCSC ID → `pull_parts.py` / `easyeda2kicad` → place on schematic via MCP or human → set fields (`LCSC`, DigiKey/MPN, value, DNP as needed).
4. After edits: run ERC; report failures; do not “fix” ERC by silencing rules unless asked.
5. Stop before PCB: leave placement/routing to the human.
6. **Do not overwrite manual schematic edits.** Prefer live `StepScreen_v1-2/*.kicad_sch` as source of truth. Never rewrite sheets from an old `backups/sch_*` snapshot unless the user explicitly asks.
7. Prefer **STEP** 3D models (`libs/stepscreen.3dshapes/*.step`) on footprints — not EasyEDA `.wrl`.
8. Custom CAD lives in `stepscreen` only — do **not** reintroduce `0_NeurotechHub` / `USER` / `FED4` references.

## Vendored custom CAD (UUID-safe)

`StepScreen_v1-1/` is an **archive** of the shipped board. Same UUID-safe retarget to project `libs/stepscreen.*` (copied from v1-2) so it opens without global `0_NeurotechHub` / `USER` / `FED4`. Do not treat v1-1 as the active design — agents work on `StepScreen_v1-2` only.

Former global libs (`0_NeurotechHub`, `USER`, `FED4`) are vendored into `libs/stepscreen.*`. Schematic symbols keep their **UUIDs**; PCB instances link by that UUID `path`, not by library nickname.

**Already-routed board policy:** schematic + PCB footprint strings were retargeted to `stepscreen:…` **in place** (UUIDs and `(at …)` preserved). After pulling these changes:

1. Reload the project in KiCad (schematic + PCB).
2. Spot-check custom parts (J1/J5/J10/J11/S1/U1/U2/BT1/X3/Y1/Y2) — positions must be unchanged.
3. If KiCad still prompts **Update PCB from Schematic**, match by UUID/reference, allow footprint lib refresh, and **do not** enable “delete footprints with no symbols.”
4. **Do not** re-annotate or delete/re-add symbols (new UUIDs orphan PCB links).

Changing only `lib:name` with identical pad geometry refreshes the lib link in place — it does **not** place parts afresh.

## What not to do

- Do not enable AI placement/routing “to save time.”
- Do not paste large copyrighted datasheet text into the repo; link MPNs / URLs instead.
- Do not treat DigiKey DNP parts as JLCPCB SMT line items — keep them DNP in the fab BOM and kit separately.
- Do not delete/re-add schematic symbols just to change library nicknames.
