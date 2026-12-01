# Star Ocean: The Last Hope — All-in-One Gameplay & QoL Mod (`TxtModLoader` Edition)

A plain-text customizable mod powered by **TxtModLoader v1.0.0** for **STAR OCEAN - THE LAST HOPE - 4K & Full HD Remaster** (PC / Steam, x64).

Every feature is live in [01_so4_mod.txt](mods/01_so4_mod.txt) — you can edit settings in Notepad **or adjust them in-game using the `F10` Mod Menu** without rebuilding any DLL.

---

## Features

### Inventory & Monster Drops
- **Max Item Limit (`$MaxItemLimit`)**: Raises the per-item carrying limit from `20` up to `255` (the maximum supported by the game's 1-byte save format).
- **100% Guaranteed Monster Drops (`$GuaranteedDrops`)**: Makes every non-empty drop slot on an enemy succeed 100% of the time.
- **Drop All Slots Per Kill (`$DropAllSlots`)**: Lets defeated enemies drop items from *all* of their drop slots instead of stopping after the first roll succeeds.
- **Bypass `-ology` Requirement (`$BypassOlogyRequirement`)**: Allows slot-0 (`-ology`) monster drops at 100% even without an active party `-ology` skill.

### Harvesting & Mining
- **Always Enable Harvesting & Mining (`$AlwaysEnableHarvestPoints`)**: Lets you gather from Harvesting and Mining points regardless of who is in the active party or what skills are learned.
- **Always Lv. 10 Harvesting/Mining (`$AlwaysLv10HarvestSkill`)**: Treats Harvesting and Mining skills as Lv. 10 (`6` gather rolls and `2.0x` SP).

### Progression & Crafting Unlocks
- **Unlock All 900 Battle Trophies (`$UnlockAllBattleTrophies`)**: Treats all 900 Battle Trophies (`1`–`900`) as unlocked in-game without altering your save data.
- **Unlock All Difficulties (`$UnlockAllDifficulties`)**: Unlocks **Universe** and **Chaos** difficulties on New Game without altering save data.
- **Unlock All Recipes at 1 Fol (`$UnlockAllRecipes1Fol`)**: Unlocks all Item Creation recipes and sets their crafting requirement to `1 Fol` (no materials required).

### Multipliers & Monster Data
- **EXP, Fol, and SP Multipliers (`$ExpMultiplier`, `$FolMultiplier`, `$SpMultiplier`)**: Scales earned EXP, Fol, and Party SP across battles, field rewards, level-ups, and chests (supports decimals such as `2.5`).
- **Kills Per Defeated Enemy (`$KillsPerDefeatedEnemy`)**: Multiplies Monster Data kill counts gained per defeated enemy (`1`–`9999`) for faster Monster Jewel progression.

### Combat, Skills, Stats & Seeds
- **Always Weakspot Damage (`$AlwaysWeakspotDamage`)**: Forces bosses with weakspot mechanics to always take full weakspot damage even when hidden or struck elsewhere.
- **Infinite Field Rings (`$InfiniteFieldRings`)**: Lets you use all field rings without owning them, keeps all rings at full charges, and prevents charge consumption.
- **Always 99 CP (`$Always99CP`)**: Sets every character's Capacity Points (CP) to `99`.
- **Always Active Passives (`$AlwaysActivePassives`)**: Keeps all learned passive skills active automatically without needing to equip them.
- **Raised Stat Caps (`$RaiseStatCaps`)**: Increases character caps to `9,999,999` HP, `999,999` MP, `32,767` menu stats, and `99,999` battle stats.
- **Raised Damage Cap (`$RaiseDamageCap`)**: Raises the battle damage cap from `99,999` to `9,999,999`.
- **Seed Effect Multiplier & Keep Seeds (`$SeedEffectMultiplier`, `$KeepSeedItems`)**: Scales stat/HP/MP gains from Seed food items (`1`–`5000x`) and optionally keeps Seed items in your inventory when used.

### Custom Bonus Board & Field / Display
- **Custom Bonus Board (`$CustomBonusBoard`, `$BonusBoardBlueJewels`, `$BonusBoardYellowJewels`, `$BonusBoardPinkJewels`, `$BonusBoardGreenJewels`)**: Overrides your Bonus Board with fixed jewel counts (`0`–`999` per color) for EXP (`+10%`/Blue), Fol (`+10%`/Yellow), post-battle Party HP/MP recovery (`+1%`/Pink), and post-battle Party SP (`+1`/Green), while locking the board so jewels never clear or break. The physical in-battle board has a hard engine limit of `14` tile slots, while rewards and the Results screen apply your full configured counts even if the combined total exceeds `14`.
- **Wandering Dungeon Assassins Only (`$WanderingDungeonAssassinsOnly`)**: Makes Wandering Dungeon obelisks always assign the *"defeat our assassins"* battle task on random floors.
- **Field Movement Speed (`$FieldMoveSpeedPercent`)**: Scales out-of-battle player movement speed (`100%` to `1000%`).
- **Borderless Windowed Mode (`$BorderlessWindow`, `$BorderlessWidth`, `$BorderlessHeight`, `$BorderlessUseCustomPos`, `$BorderlessPosX`, `$BorderlessPosY`)**: Converts Windowed mode into a clean borderless window (never stuck always-on-top) with automatic D3D11 viewport syncing.

### Save Protection & Antivirus Workaround
- **Atomic Saves & Automatic Fallback (`$SaveWorkaroundMode`)**: Writes saves safely via `.tmp` files + atomic replace, and automatically migrates and redirects saves to a fallback folder if Windows Controlled Folder Access, third-party antivirus Ransomware Protection, OneDrive sync locks, or non-ANSI characters in a Windows username block writes to `Documents`.

---

## Installation

1. Open your **STAR OCEAN - THE LAST HOPE - 4K & Full HD Remaster** game folder (the folder containing `StarOceanTheLastHope.exe`).
   - In Steam: right-click the game in your Library -> **Manage** -> **Browse local files**.
2. Copy the following items into that game folder next to `StarOceanTheLastHope.exe`:
   - **`XINPUT1_3.dll`** (the `TxtModLoader` x64 proxy DLL)
   - **`modloader.ini`**
   - The entire **`mods\`** folder (containing `01_so4_mod.txt`)
   *(If upgrading from the older standalone DLL mod, delete the old `so4_mod.ini`, `so4_mod.log`, and `so4_mod.prev.log` files so only the `TxtModLoader` files remain.)*
3. Launch the game normally through Steam.

---

## In-Game Controls & Settings Persistence

| Key | Action |
| :---: | :--- |
| **`F10`** | Open / Close the in-game **TxtModLoader Mod Menu** (4 Star Ocean 4 tabs). Any changes save automatically to `mods\mod_settings.ini`. Most options apply **live immediately**; options marked **`[Restart]`** (static engine patches) take effect on the next game launch. |
| **`F5`** | Manually hot-reload `mods\01_so4_mod.txt` *(intended for title screen / out-of-game `.txt` edits; avoid pressing mid-gameplay while threads/hooks are running)*. |
| **`F9`** | Toggle the live `TxtModLoader` debug console window. Startup and diagnostic logs are written to **`modloader.log`** (previous run: **`modloader.prev.log`**). |

---

## Configuration Reference (`[Vars]` in `mods\01_so4_mod.txt`)

You can configure all settings either inside the **`F10`** in-game menu OR by editing the `[Vars]` block in `mods\01_so4_mod.txt` (`1` = Enabled, `0` = Disabled / vanilla):

### Save Protection & Diagnostics

| Variable | Default | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `$DebugLogging` | `0` | `0` / `1` | Set to `1` to log detailed save/init diagnostics in `modloader.log`. |
| `$SaveWorkaroundMode` | `1` | `0`, `1`, `2`, `3` | `0` = Vanilla saving.<br>`1` = **Auto (Recommended)**: uses atomic `.tmp` saves in `Documents`; automatically migrates & falls back if `Documents` blocks writes.<br>`2` = Always save to `<GameFolder>\SaveData\<SteamID>\`.<br>`3` = Always save to `%LOCALAPPDATA%\SO4ModSaves\<SteamID>\`. |

### Inventory, Drops & Harvesting

| Variable | Default | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `$MaxItemLimit` | `255` | `20`–`255` | Maximum number of each item you can hold (vanilla = `20`, max valid = `255`). |
| `$GuaranteedDrops` | `1` | `0` / `1` | Makes all non-empty monster drop slots drop at a 100% rate. |
| `$DropAllSlots` | `1` | `0` / `1` | Lets each defeated enemy drop all of its item slots instead of stopping after the first drop. |
| `$BypassOlogyRequirement` | `1` | `0` / `1` | Allows slot-0 (`-ology`) monster drops at 100% without needing an `-ology` skill in the party. |
| `$AlwaysEnableHarvestPoints` | `1` | `0` / `1` | Allows using Harvesting and Mining points regardless of party composition or skills. |
| `$AlwaysLv10HarvestSkill` | `1` | `0` / `1` | Always treats Harvesting and Mining skills as Lv. 10 (`6` RNG rolls, `2.0x` SP). |

### Progression, Multipliers & Monster Data

| Variable | Default | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `$UnlockAllBattleTrophies` | `1` | `0` / `1` | Treats all 900 Battle Trophies (`1`–`900`) as unlocked without modifying save data. |
| `$UnlockAllDifficulties` | `1` | `0` / `1` | Unlocks **Universe** and **Chaos** difficulties on New Game. |
| `$UnlockAllRecipes1Fol` | `1` | `0` / `1` | Unlocks all Item Creation recipes and sets crafting cost to `1 Fol`. |
| `$ExpMultiplier` | `1.0` | Decimal `>= 0.0` | Multiplies EXP earned (vanilla = `1.0`; e.g., `2.5`). |
| `$FolMultiplier` | `1.0` | Decimal `>= 0.0` | Multiplies Fol earned (vanilla = `1.0`). |
| `$SpMultiplier` | `1.0` | Decimal `>= 0.0` | Multiplies Party SP earned (vanilla = `1.0`). |
| `$KillsPerDefeatedEnemy` | `100` | `1`–`9999` | Number of kills added to Monster Data per enemy defeated (vanilla = `1`). |

### Combat, Skills, Stats & Seeds

| Variable | Default | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `$AlwaysWeakspotDamage` | `1` | `0` / `1` | Bosses with weakspot mechanics always take full weakspot damage regardless of state or hit location. |
| `$InfiniteFieldRings` | `1` | `0` / `1` | All field rings are usable without owning them, remain at full charges, and never spend charges. |
| `$Always99CP` | `1` | `0` / `1` | Raises every character's Capacity Points (CP) to always be `99`. |
| `$AlwaysActivePassives` | `1` | `0` / `1` | Keeps all learned passive skills active without equipping them. |
| `$RaiseStatCaps` | `1` | `0` / `1` | Raises stat caps (HP `9,999,999`, MP `999,999`, menu stats `32,767`, battle stats `99,999`). |
| `$RaiseDamageCap` | `1` | `0` / `1` | Raises battle damage cap from `99,999` to `9,999,999`. |
| `$SeedEffectMultiplier` | `1` | `1`–`5000` | Multiplier applied to stat/HP/MP gains from Seed food items (`1` = vanilla effect). |
| `$KeepSeedItems` | `1` | `0` / `1` | Prevents Seed food items from being consumed when used (`0` = consumed normally). |

### Bonus Board

> **Physical Slot Limit vs. Reward Count:** The game's physical Bonus Board UI and battle state array have a hard limit of **14 jewel slots**. When `$CustomBonusBoard = 1`, the right-side battle board shows up to 14 representative tiles (distributing slots proportionally if the combined total exceeds 14), while post-battle rewards and the Battle Results screen apply the exact per-color counts you configure below (`0`–`999` each).

| Variable | Default | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `$CustomBonusBoard` | `1` | `0` / `1` | Overrides the Bonus Board with the fixed jewel counts below and prevents jewels from breaking or clearing. |
| `$BonusBoardBlueJewels` | `14` | `0`–`999` | Blue Jewels (Critical Finish): **+10% EXP** per jewel (also adds with Ambush Bonus). |
| `$BonusBoardYellowJewels` | `14` | `0`–`999` | Yellow Jewels (Multi-kill): **+10% Fol** per jewel. |
| `$BonusBoardPinkJewels` | `14` | `0`–`999` | Pink Jewels (Skill-Only Finish): **+1% Party HP & MP** restored after battle per jewel. |
| `$BonusBoardGreenJewels` | `14` | `0`–`999` | Green Jewels (Survive an Ambush): **+1 Party SP** gained after battle per jewel. |

### Field, Dungeon & Display

| Variable | Default | Valid Values | Description |
| :--- | :---: | :--- | :--- |
| `$WanderingDungeonAssassinsOnly` | `1` | `0` / `1` | Forces Wandering Dungeon obelisks to assign the *"defeat our assassins"* battle task on random floors. |
| `$FieldMoveSpeedPercent` | `150` | `100`–`1000` | Out-of-battle movement speed percentage (`100` = vanilla `1.0x` speed). |
| `$GameResolution` | `0` | `0`–`8` | Live internal 3D rendering resolution (`0` = use in-game Display Settings menu; `1` = `1280x720`, `2` = `1920x1080`, `3` = `2560x1440`, `4` = `3840x2160`, `5` = `1280x800`, `6` = `1920x1200`, `7` = `2560x1600`, `8` = `3840x2400`). |
| `$BorderlessWindow` | `1` | `0` / `1` | Converts Windowed or Fullscreen mode into a borderless window (never stays always-on-top; unchecking restores normal Windowed mode). |
| `$BorderlessWidth` | `0` | `0` or pixels (`>= 320`) | Borderless window width in pixels (`0` = automatically match monitor width). |
| `$BorderlessHeight` | `0` | `0` or pixels (`>= 240`) | Borderless window height in pixels (`0` = automatically match monitor height). |
| `$BorderlessUseCustomPos` | `0` | `0` / `1` | Set to `1` to position the window using `$BorderlessPosX` / `$BorderlessPosY` instead of auto-centering. |
| `$BorderlessPosX` | `0` | Integer (pixels) | Optional X coordinate for the top-left corner when `$BorderlessUseCustomPos = 1`. |
| `$BorderlessPosY` | `0` | Integer (pixels) | Optional Y coordinate for the top-left corner when `$BorderlessUseCustomPos = 1`. |

---

## Save Protection & Troubleshooting

By default, *Star Ocean: The Last Hope* saves inside:
`Documents\My Games\STAR OCEAN THE LAST HOPE - 4K & Full HD Remaster\SaveData\<SteamID>\`

Windows Controlled Folder Access, third-party antivirus Ransomware Shield, OneDrive locking, or non-ANSI characters in a Windows username can cause Windows to return `Access is denied` (`Win32 Error 5`) when saving.

With `$SaveWorkaroundMode = 1` (default), if atomic saving to `Documents` is blocked, the mod automatically copies valid saves and redirects saves/loads to the first writable fallback folder:
1. `<GameFolder>\SaveData\<SteamID>\`
2. `%LOCALAPPDATA%\SO4ModSaves\<SteamID>\`
3. `C:\Users\Public\SO4ModSaves\<SteamID>\`

To troubleshoot any issue, open **`modloader.log`** in the game folder (or set `$DebugLogging = 1` in `01_so4_mod.txt` / the `F10` menu and reproduce the issue).

---

## Uninstallation & Project Structure

- To uninstall from your game folder, delete **`XINPUT1_3.dll`**, **`modloader.ini`**, **`mods\`**, and any `modloader*.log` files.
  *(If the save workaround activated, copy your `.BIN` files from `<GameFolder>\SaveData\<SteamID>\` back into your `Documents\My Games\...\SaveData\<SteamID>\` folder first.)*
- Project workspace notes:
  - **`mods\01_so4_mod.txt`**: Main text mod loaded by `TxtModLoader`.
  - **`mods\00_example_template.txt`** & **`AI_MOD_GUIDE.md`**: `TxtModLoader` reference & template.
  - **`legacy_cpp_dll\`**: Archived source code & build script of the earlier standalone C++ DLL build.
