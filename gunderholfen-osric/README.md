# Gunderholfen Mega-Dungeon (ARS / OSRIC) — Foundry VTT Module

Drop-in Foundry VTT (V12, V13 & V14) Compendium Module for *Gunderholfen*, requiring the **ARS** system and **osric-compendium** module.

## Installation

### Option A: Remote Install in Foundry VTT (Recommended)
1. In Foundry VTT Setup, go to **Add-on Modules → Install Module**.
2. Paste this **Manifest URL** and click **Install**:
   `https://raw.githubusercontent.com/iaremonkey/FoundryModules/main/gunderholfen-osric/module.json`
3. Upload the 32 map images to `Data/assets/Gunderholfen/Maps/` (using `node scripts/upload_maps_azure.mjs --all --sas "..."`).
4. Launch your World and enable **OSRIC Compendium** and **Gunderholfen Mega-Dungeon (ARS / OSRIC)** in **Manage Modules**.
5. On load, the **Gunderholfen Setup Wizard** popup automatically opens for the GM with live environment checks and 3 one-click setup presets:
   - **Ideal Full Setup (Recommended):** Imports all 6 Companion Macros, 28 Items, 971 Actors, 33 Journals, 171 RollTables, & 32 Scenes, then links all teleporters & map pins.
   - **Quick Starter Pack:** Imports the Area Map, Longfelt, Level 1A–1C, and supporting Actors/Journals/RollTables.
   - **Compendium-Only (Lean World):** Saves folder settings and imports only the 6 Companion Macros so you can drag content in on demand.
   - Re-open anytime from **Configure Settings → Gunderholfen Setup Wizard** or the **`Gunderholfen: Open Setup Wizard`** macro.

### Option B: Manual / Azure Files Upload
1. Copy this entire `gunderholfen-osric/` folder into your Foundry VTT `Data/modules/` directory (or upload to Azure Files using `node scripts/upload_module_azure.mjs --sas "..."`).
2. Upload the 32 map images to `Data/assets/Gunderholfen/Maps/` (using `node scripts/upload_maps_azure.mjs --all --sas "..."`).
3. Launch Foundry VTT, enable **OSRIC Compendium** and **Gunderholfen Mega-Dungeon (ARS / OSRIC)** in **Manage Modules**.

## Included Compendium Packs (under the `Gunderholfen` Compendium Folder)
- **Gunderholfen - Actors:** 971 ARS/OSRIC Monsters & NPCs in 31 subfolders.
- **Gunderholfen - Items (Priests of Afraah):** Custom Class, 5 Class Features & 22 Custom Spells (Levels 1–7).
- **Gunderholfen - Journals:** 33 Journals (1,040 Pages) with live Compendium `@UUID` cross-links.
- **Gunderholfen - RollTables:** 171 RollTables with 244 automatic recursive sub-table rolls & Actor links.
- **Gunderholfen - Scenes:** All 32 Maps (5 outdoor/area/city + 27 dungeons with zero padding, watertight walls, lighting, traps, pins & Teleportation Regions). Importing Scenes into your World automatically links their two-way Teleportation Regions!
- **Gunderholfen - Macros:** 6 companion utility macros (Setup Wizard, Scene Re-Linker, Master Map/Token Importer, YouSeeThis Token Filler, Priests of Afraah OSRIC Spells Importer, World-to-Compendium Sync).
