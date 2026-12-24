# Changelog

All notable changes to **Gunderholfen Mega-Dungeon (ARS / OSRIC)** (`gunderholfen-osric`) will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] - 2026-12-24

### Added
- **Interactive GM Setup Wizard popup & helper automation** (`src/module/gunderholfen-osric.mjs`):
  - Auto-opens for GMs on world load (with a *"Don't show again"* toggle, also re-openable via **Configure Settings → Gunderholfen Setup Wizard** or the new **`Gunderholfen: Open Setup Wizard`** companion macro).
  - Live environment & asset checks: **ARS** system status (with 1-click **Set Variant 0** fix if ARS is on another variant), **`osric-compendium`** enabled check, map image count out of **32**, optional **YouSeeThis** token count, and already-imported World document counts.
  - Editable `Maps Base Folder` and `YouSeeThis Tokens Folder` settings with **Re-Check**.
  - **3 one-click setup presets** using folder-preserving batched imports (`keepId: true`), auto-casing Scene image resolution, and Foundry V14 default `Level` background sync:
    - **Ideal Full Setup (Recommended):** Imports all 6 Companion Macros, 28 Items, 971 Actors, 33 Journals, 171 RollTables, & 32 Scenes, then links all teleporters & map pins.
    - **Quick Starter Pack:** Imports Companion Macros, Priests of Afraah Items, Level 1A–1C + Longfelt/Swamp Actors, Journals, RollTables, & 5 Starter Scenes (`Area Map`, `Longfelt`, `L1A–1C`).
    - **Compendium-Only (Lean World):** Saves folder settings and imports only the 6 Companion Macros (auto-relinking stays active on `createScene`).
  - Optional post-setup launchers for **Priests of Afraah + OSRIC Spells**, **YouSeeThis Token Filler**, and **Master Map & Token Importer**, plus a **Quick Tools** bar and GM-whisper setup summary card.
- **6th Companion Macro:** `Gunderholfen: Open Setup Wizard` added to `gunderholfen-macros`.
- **Changelog integration:** Wired Foundry VTT's native `changelog` manifest field and automated publishing of `CHANGELOG.md` + versioned release notes to `iaremonkey/FoundryModules`.

### Changed
- Moved module runtime code into a standalone source file (`src/module/gunderholfen-osric.mjs`) copied during `npm run build:module`.
- Gitignored pre-compiled `modules/gunderholfen-osric/` build output and updated GitHub Actions to publish namespaced multi-module releases (`gunderholfen-osric-v<version>`) to [`iaremonkey/FoundryModules`](https://github.com/iaremonkey/FoundryModules).
- Bumped `package.json` and `module.json` to `1.2.0`.

## [1.1.0] - 2026-12-24

### Added
- **32nd Scene — Unkeyed Area Map (`Gunderholfen - Area Map (Longfelt & Surrounds)`):**
  - Uses `Gunderholfen_area_map_unkeyed.jpg` (`2265×2273`, `padding: 0`, `1 mi`/hex with invisible grid) as a bright outdoor map.
  - **22 direct-to-page Journal Map Pins** with cross-journal overrides and curly/straight apostrophe normalization (`Gunderholfen (Dungeon Entrance)` → `Level 1A - Kobolds / Entrance`, `Abandoned Tower` → `Appendix 5 - Tower in the Swamp / Overview`, remaining landmarks → `Appendix 4 - Longfelt & Surrounds` including `Balor’s Rent`).
  - **Two-way Teleportation Regions** linking `Gunderholfen Area Map` ↔ `Longfelt City` and `Gunderholfen Area Map` ↔ `Level 1A - Kobolds (Entrance)` (**93** total portals, **92/92** resolved).
- **GitHub Actions CI/CD workflow** (`.github/workflows/build-module.yml`) with SHA-256 repository checkout, automated builds, all 6 validation suites, zip verification, artifact uploads, and GitHub Release publishing.
- Updated `scripts/upload_maps_azure.mjs` to support `--all` across all 32 cataloged maps (including `Gunderholfen Area Map/`).
- Added regression checks for `tokenMoveIn` trap guards, V14 `teleportToken` `destinations` array schema, and remote-install `module.json` URLs.

### Fixed
- **Trap flooding during scene creation:**
  - Switched all **95** dungeon Trap Regions from `events: ["tokenEnter"]` to `events: ["tokenMoveIn"]` so creating tokens inside a region never trips traps.
  - Reordered both scene importer macros to place **Tokens before Regions**.
  - Guarded trap `executeScript` behaviors to run only on `tokenMoveIn`, active GM client, visible tokens, and PC/player-owned tokens (sanitizing backticks and `$`).
  - Added automatic upgrade of legacy `tokenEnter` Trap Regions inside `relinkWorldScenes()`.
- **Foundry V14 `RegionBehavior` validation error (`destinations.0: may not be null`):**
  - Migrated all `teleportToken` behaviors from legacy string `system.destination` to Foundry V14 `system.destinations` UUID array (with V12/V13 fallback in the Master Importer Macro).
  - Added automatic repair of invalid `RegionBehavior` documents (`reg.behaviors.invalidDocumentIds`) inside `relinkWorldScenes()`.

## [1.0.0] - 2026-12-24

### Added
- Initial Foundry VTT ARS (OSRIC) Compendium Module (`gunderholfen-osric`) with strict dependencies on system `ars` and module `osric-compendium`, compiled into 6 LevelDB packs under a single `Gunderholfen` Compendium folder:
  - **Actors (`gunderholfen-actors`):** 971 ARS/OSRIC Monsters & NPCs across 31 subfolders (89.9% backed directly by `osric-compendium`, 0 AC mismatches, 204 ranged ammo links, 119 pre-wired spellcasters).
  - **Items (`gunderholfen-items`):** Priests of Afraah custom class, 5 class features, and 22 custom/variant spells (Levels 1–7) linked to 43 `osric-compendium` references.
  - **Journals (`gunderholfen-journals`):** 33 interlinked Journals (1,040 pages, 898 HTML tables, 683 stat cards) with 3,250 live Compendium `@UUID` links.
  - **RollTables (`gunderholfen-rolltables`):** 171 RollTables (10 subfolders) with 244 automatic recursive sub-table rolls, 1,024 Actor links, 0 cycles, and verified core icons.
  - **Scenes (`gunderholfen-scenes`):** 31 maps (4 outdoor/city + 27 dungeons) with `padding: 0`, watertight walls/doors (0 cracks, 0 dangling doors), 3-tone GM contrast + dark player view, dynamic lighting, direct room pins, traps, inter-map Teleportation Regions, and 1,670 floor-verified dungeon tokens.
  - **Macros (`gunderholfen-macros`):** Companion utility macros (`Re-Link Imported Scenes`, `Master Map & Token Importer`, `YouSeeThis Token Filler`, `Priests of Afraah Importer`, `World-to-Compendium Sync`).
- Obsidian.md vault (33 interlinked notes, 692 `[[wikilinks]]`) and single complete Markdown document.
- Azure Files uploaders for YouSeeThis tokens, Gunderholfen maps, and the compiled module.
