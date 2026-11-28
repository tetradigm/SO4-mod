# Star Ocean: The Last Hope — All-in-One Gameplay & QoL Mod

A standalone PC mod (`XINPUT1_3.dll` + `so4_mod.ini`) for **STAR OCEAN - THE LAST HOPE - 4K & Full HD Remaster** (Steam).

Every feature is configurable in `so4_mod.ini` so you can turn individual tweaks on or off, adjust multipliers, and customize window behavior without modifying any game files on disk.

---

## Features

### Inventory & Monster Drops
- **Max Item Limit (`MaxItemLimit`)**: Raises the per-item carrying limit from `20` up to `255` (the maximum supported by the game's 1-byte save format).
- **100% Guaranteed Monster Drops (`GuaranteedDrops`)**: Makes every non-empty drop slot on an enemy succeed 100% of the time.
- **Drop All Slots Per Kill (`DropAllSlots`)**: Lets defeated enemies drop items from *all* of their drop slots instead of stopping after the first roll succeeds.
- **Bypass `-ology` Requirement (`BypassOlogyRequirement`)**: Allows slot-0 (`-ology`) monster drops at 100% even without an active party `-ology` skill.

### Harvesting & Mining
- **Always Enable Harvesting & Mining (`AlwaysEnableHarvestPoints`)**: Lets you gather from Harvesting and Mining points regardless of who is in the active party or what skills are learned.
- **Always Lv. 10 Harvesting/Mining (`AlwaysLv10HarvestSkill`)**: Treats Harvesting and Mining skills as Lv. 10 (`6` gather rolls and `2.0x` SP).

### Progression & Crafting Unlocks
- **Unlock All 900 Battle Trophies (`UnlockAllBattleTrophies`)**: Treats all 900 Battle Trophies (`1`–`900`) as unlocked in-game without altering your save data.
- **Unlock All Difficulties (`UnlockAllDifficulties`)**: Unlocks **Universe** and **Chaos** difficulties on New Game without altering save data.
- **Unlock All Recipes at 1 Fol (`UnlockAllRecipes1Fol`)**: Unlocks all Item Creation recipes and sets their crafting requirement to `1 Fol` (no materials required).

### Multipliers & Monster Data
- **EXP, Fol, and SP Multipliers (`ExpMultiplier`, `FolMultiplier`, `SpMultiplier`)**: Scales earned EXP, Fol, and Party SP across battles, field rewards, level-ups, and chests (supports decimals such as `2.5`).
- **Kills Per Defeated Enemy (`KillsPerDefeatedEnemy`)**: Multiplies Monster Data kill counts gained per defeated enemy (`1`–`9999`) for faster Monster Jewel progression.

### Combat, Skills, Stats & Seeds
- **Always Weakspot Damage (`AlwaysWeakspotDamage`)**: Forces bosses with weakspot mechanics to always take full weakspot damage even when hidden or struck elsewhere.
- **Infinite Field Rings (`InfiniteFieldRings`)**: Lets you use all field rings without owning them, keeps all rings at full charges, and prevents charge consumption.
- **Always 99 CP (`Always99CP`)**: Sets every character's Capacity Points (CP) to `99`.
- **Always Active Passives (`AlwaysActivePassives`)**: Keeps all learned passive skills active automatically without needing to equip them.
- **Raised Stat Caps (`RaiseStatCaps`)**: Increases character caps to `9,999,999` HP, `999,999` MP, `32,767` menu stats, and `99,999` battle stats.
- **Raised Damage Cap (`RaiseDamageCap`)**: Raises the battle damage cap from `99,999` to `9,999,999`.
- **Seed Effect Multiplier & Keep Seeds (`SeedEffectMultiplier`, `KeepSeedItems`)**: Scales stat/HP/MP gains from Seed food items (`1`–`5000x`) and optionally keeps Seed items in your inventory when used.

### Field, Post-Game Dungeon & Display
- **Wandering Dungeon Assassins Only (`WanderingDungeonAssassinsOnly`)**: Makes Wandering Dungeon obelisks always assign the *"defeat our assassins"* battle task on random floors.
- **Field Movement Speed (`FieldMoveSpeedPercent`)**: Scales out-of-battle player movement speed (`100%` to `1000%`).
- **Borderless Windowed Mode (`BorderlessWindow`)**: Converts Windowed mode into a clean borderless window (never stuck always-on-top) with customizable size and optional screen coordinates.

### Save Protection & Antivirus Workaround
- **Atomic Saves & Automatic Fallback (`SaveWorkaroundMode`)**: Writes saves safely via temporary files + rename, and automatically migrates and redirects saves to a fallback folder if Windows Controlled Folder Access, third-party antivirus Ransomware Protection, OneDrive sync locks, or special characters in your Windows username block writes to `Documents`.

---

## Installation

1. Open your **STAR OCEAN - THE LAST HOPE - 4K & Full HD Remaster** game folder (the folder containing `StarOceanTheLastHope.exe`).
   - In Steam: right-click the game in your Library -> **Manage** -> **Browse local files**.
2. Copy **`XINPUT1_3.dll`** and **`so4_mod.ini`** into that folder right next to `StarOceanTheLastHope.exe`.
3. *(Optional)* Open **`so4_mod.ini`** in Notepad to customize any settings (see below), then save the file.
4. Launch the game normally through Steam.

On startup, the mod writes a status log to **`so4_mod.log`** in the same folder so you can confirm every enabled feature initialized with `OK`.

---

## Configuration (`so4_mod.ini`)

- Open `so4_mod.ini` with any text editor (such as Notepad).
- Lines starting with `;` are comments.
- For toggle options: **`1` = Enabled**, **`0` = Disabled (vanilla game behavior)**.
- Save `so4_mod.ini` and **restart the game** for changes to take effect.

### Save Protection & Diagnostics

| Setting | Default (`so4_mod.ini`) | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `DebugLogging` | `0` | `0` / `1` | Set to `1` to write detailed environment checks, crash info, and every save/load operation to `so4_mod.log`. |
| `SaveWorkaroundMode` | `1` | `0`, `1`, `2`, `3` | `0` = Vanilla saving.<br>`1` = **Auto (Recommended)**: uses atomic `.tmp` saves in `Documents`; automatically migrates & falls back if `Documents` blocks writes.<br>`2` = Always save to `<GameFolder>\SaveData\<SteamID>\`.<br>`3` = Always save to `%LOCALAPPDATA%\SO4ModSaves\<SteamID>\`. |

### Inventory, Drops & Harvesting

| Setting | Default (`so4_mod.ini`) | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `MaxItemLimit` | `255` | `20`–`255` | Maximum number of each item you can hold (vanilla = `20`, max valid = `255`). |
| `GuaranteedDrops` | `1` | `0` / `1` | Makes all non-empty monster drop slots drop at a 100% rate. |
| `DropAllSlots` | `1` | `0` / `1` | Lets each defeated enemy drop all of its item slots instead of stopping after the first successful drop. |
| `BypassOlogyRequirement` | `1` | `0` / `1` | Allows slot-0 (`-ology`) monster drops at 100% without needing an `-ology` skill in the party. |
| `AlwaysEnableHarvestPoints` | `1` | `0` / `1` | Allows using Harvesting and Mining points regardless of party composition or skills. |
| `AlwaysLv10HarvestSkill` | `1` | `0` / `1` | Always treats Harvesting and Mining skills as Lv. 10 (`6` RNG rolls, `2.0x` SP). |

### Progression, Multipliers & Monster Data

| Setting | Default (`so4_mod.ini`) | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `UnlockAllBattleTrophies` | `1` | `0` / `1` | Treats all 900 Battle Trophies (`1`–`900`) as unlocked without modifying save data. |
| `UnlockAllDifficulties` | `1` | `0` / `1` | Unlocks **Universe** and **Chaos** difficulties on New Game. |
| `UnlockAllRecipes1Fol` | `1` | `0` / `1` | Unlocks all Item Creation recipes and sets crafting cost to `1 Fol`. |
| `ExpMultiplier` | `1.0` | Decimal `>= 0.0` | Multiplies EXP earned (vanilla = `1.0`; e.g., `2.5`). |
| `FolMultiplier` | `1.0` | Decimal `>= 0.0` | Multiplies Fol earned (vanilla = `1.0`). |
| `SpMultiplier` | `1.0` | Decimal `>= 0.0` | Multiplies Party SP earned (vanilla = `1.0`). |
| `KillsPerDefeatedEnemy` | `100` | `1`–`9999` | Number of kills added to Monster Data per enemy defeated (vanilla = `1`). |

### Combat, Skills, Stats & Seeds

| Setting | Default (`so4_mod.ini`) | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `AlwaysWeakspotDamage` | `1` | `0` / `1` | Bosses with weakspot mechanics always take full weakspot damage regardless of state or hit location. |
| `InfiniteFieldRings` | `1` | `0` / `1` | All field rings are usable without owning them, remain at full charges, and never spend charges. |
| `Always99CP` | `1` | `0` / `1` | Raises every character's Capacity Points (CP) to always be `99`. |
| `AlwaysActivePassives` | `1` | `0` / `1` | Keeps all learned passive skills active without equipping them. |
| `RaiseStatCaps` | `1` | `0` / `1` | Raises stat caps (HP `9,999,999`, MP `999,999`, menu stats `32,767`, battle stats `99,999`). |
| `RaiseDamageCap` | `1` | `0` / `1` | Raises battle damage cap from `99,999` to `9,999,999`. |
| `SeedEffectMultiplier` | `1` | `1`–`5000` | Multiplier applied to stat/HP/MP gains from Seed food items (`1` = vanilla effect). |
| `KeepSeedItems` | `1` | `0` / `1` | Prevents Seed food items from being consumed when used (`0` = consumed normally). |

### Field, Dungeon & Display

| Setting | Default (`so4_mod.ini`) | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `WanderingDungeonAssassinsOnly` | `1` | `0` / `1` | Forces Wandering Dungeon obelisks to assign the *"defeat our assassins"* battle task on random floors. |
| `FieldMoveSpeedPercent` | `150` | `100`–`1000` | Out-of-battle movement speed percentage (`100` = vanilla `1.0x` speed). |
| `BorderlessWindow` | `1` | `0` / `1` | Converts Windowed mode into a borderless window (never stays always-on-top). **Tip:** Set **Screen Mode** to **Windowed** in the in-game Graphics settings. |
| `BorderlessWidth` | `0` | `0` or pixels (`>= 320`) | Borderless window width in pixels (`0` = automatically match monitor width). |
| `BorderlessHeight` | `0` | `0` or pixels (`>= 240`) | Borderless window height in pixels (`0` = automatically match monitor height). |
| `BorderlessPosX` | *(commented)* | Integer (pixels) | Optional X coordinate for the top-left corner. Leave commented (`;BorderlessPosX=0`) to auto-center on the monitor. |
| `BorderlessPosY` | *(commented)* | Integer (pixels) | Optional Y coordinate for the top-left corner. Leave commented (`;BorderlessPosY=0`) to auto-center on the monitor. |

---

## Save Protection, Fallback Locations & Troubleshooting

### Why "Save failed" happens on some PCs (and how this mod handles it)
By default, *Star Ocean: The Last Hope* saves inside your Windows `Documents` folder:
`Documents\My Games\STAR OCEAN THE LAST HOPE - 4K & Full HD Remaster\SaveData\<SteamID>\`

Windows Security **Controlled Folder Access**, third-party antivirus **Ransomware Shield**, **OneDrive** cloud locking, or non-English/non-ANSI characters in a Windows username can cause Windows to deny write access (`ERROR_ACCESS_DENIED`) when the modded game attempts to write `.BIN` save files.

With `SaveWorkaroundMode=1` (default):
1. The mod first tries writing safely via a `.tmp` file in your normal `Documents` save folder.
2. If Windows blocks that write, the mod automatically copies your existing valid `SYS-DATA.BIN` and `USR-DATA01..20.BIN` files and redirects saves/loads to the first writable fallback folder:
   - `<GameFolder>\SaveData\<SteamID>\`
   - `%LOCALAPPDATA%\SO4ModSaves\<SteamID>\`
   - `C:\Users\Public\SO4ModSaves\<SteamID>\`
3. A small `.so4_fallback_active` marker remembers the active fallback folder across restarts so your saves continue to load seamlessly.

### Checking Logs
- **`so4_mod.log`**: Created in the game folder on every launch (the previous run's log is kept as **`so4_mod.prev.log`**).
- If a feature does not appear to work or saving fails:
  1. Open `so4_mod.ini` and set `DebugLogging=1`.
  2. Launch the game and reproduce the issue.
  3. Check `so4_mod.log` for `[ERROR]`, `[WARN]`, `[DIAGNOSIS]`, or `FAILED` lines.

---

## Uninstallation & Save Compatibility

To uninstall the mod cleanly:
1. Delete **`XINPUT1_3.dll`** and **`so4_mod.ini`** (and optionally `so4_mod.log` / `so4_mod.prev.log`) from your game folder.
2. **Note on Fallback Saves:** If the save workaround activated on your PC and redirected saves into `<GameFolder>\SaveData\<SteamID>\` (or `%LOCALAPPDATA%\SO4ModSaves\<SteamID>\`), copy your `.BIN` files from that folder back to `Documents\My Games\STAR OCEAN THE LAST HOPE - 4K & Full HD Remaster\SaveData\<SteamID>\` before removing the mod so the unmodded game sees your latest saves.
3. Unlocks such as `UnlockAllBattleTrophies` and `UnlockAllDifficulties` work purely in memory and do not permanently alter your save files. *(Items held above `20`, raised character stats, or already-unlocked Crafting Recipes stored in a save file will remain in that save file.)*

---

## Building from Source (Optional)

The mod is written entirely from scratch in C++ using only standard C++ and Windows SDK APIs (no external third-party libraries required).

To compile `XINPUT1_3.dll` yourself:
1. Install Visual Studio (or Visual Studio Build Tools) with the **"Desktop development with C++"** workload.
2. Run **`build.bat`** from the project folder. It builds `proxy.cpp`, `patcher.cpp`, and `mod.cpp` with `xinput1_3.def` into `XINPUT1_3.dll`.
