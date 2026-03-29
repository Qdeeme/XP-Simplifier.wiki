# Configuration

- All configuration files are located in: `config/Xp Simplifier/`.
- All files are loaded once at startup so no changes allowed at runtime:

-  File Structure

| File | Purpose | Format | Reload |
|------|---------|--------|--------|
| `config.json` | Global settings & flags | JSON | Requires restart |
| `Blocks.json` | Block + Block XP values | JSON  | Requires restart |
| `Entities.json` | Entity + Entity XP values | JSON | Requires restart |
| `Crops.json` | Crop + Crop XP values | JSON | Requires restart |
| `Smelting.json` | Recipe + Recipe XP values | JSON  | Requires restart |
| `Trading.json` | Merchant + Trading XP values | JSON | Requires restart |


# Core + Main Config File
-  The core system manages global XP behavior and determines whether the mod is active.

- Current "ConfigVersion": "3.0"

Main config file -> `config.json`:

| Setting | Type | Default | Purpose |
|---------|------|---------|---------|
| `orbsEnabled` | boolean | `false` | If `true`, XP orbs spawn normally; if `false`, orbs are prevented. Keep it `false` to avoid XP duplication/bugs/etc. |
| `blockBreakXpEnabled` | boolean | `true` | Enable/disable XP from breaking blocks |
| `cropXpEnabled` | boolean | `true` | Enable/disable XP from breaking fully-grown crops |
| `entityKillXpEnabled` | boolean | `true` | Enable/disable XP from killing entities |
| `xpSmeltingEnabled` | boolean | `true` | Enable/disable XP from smelting/cooking |
| `tradingXpEnabled` | boolean | `true` | Enable/disable XP from trading with merchants |
| `tradingPlayerXp` | String | on | **`"on"`** Use custom mod XP values from `Trading.json` assigned to `"playerXp"`. / **`"vanilla"`** Use vanilla Minecraft XP rules. / **`"off"`** No XP granted to player |
| `merchantXp` | String | off | **`"on"`** Use custom mod XP values from `Trading.json` assigned to `"merchantXp"`. / **`"off"`** Use vanilla Minecraft XP rules. If you want to cancel the XP gaining by merchants, set `Fixed` values as `0` inside `Trading.json` file |
| `xpRepairEnabled` | boolean | `true` | Enable/disable the mending rework anvil repair system |
| `durabilityPerLevel` | int | 100 | Durability restored per XP level |
| `maxAnvilRepairCost` | int | 40 | Maximum XP levels cap in anvil repair |


<img width="824" height="496" alt="image" src="https://github.com/user-attachments/assets/63045f62-0262-449e-88ab-8d986fdf07e1" />





# Blocks.json

Keep in mind that there's no custom tags implemented yet so be careful while configuring persistent blocks like wood/dirt/etc. It may cause infinite XP glitch.
Blocks are organized by **categories** (user-friendly names / can be custom):

```json
{
  "[Category]": {
    "blocks": {
      "[modid]:[block_id]": { 
        "type": "Fixed" | "Random",
        if Fixed:
        "fixed": 0
        if Random:
        "min": 0,
        "max": 5
      }
   }
}
```

 - How It Works

1. When a block is broken, the mod checks `blockBreakXpEnabled`
2. If enabled, it looks up the block ID
3. The XP value is retrieved and applied to the player
4. If the block is not configured, no XP is granted (no vanilla fallback so all modded blocks like ores need to be added manually)


# Entities.json

XP rewarded for killing entities (mobs, bosses, etc).
- Entities are organized by **categories**:
```json
{
  "[Category]": {
    "entities": {
      "[modid]:[entity_id]": { 
        "type": "Fixed" | "Random",
        if Fixed:
        "fixed": 0
        if Random:
        "min": 0,
        "max": 5
      }
   }
}
```
 - How It Works

1. When an entity is killed, the mod checks if `entityKillXpEnabled`
2. It looks up the entity type
3. The XP value is retrieved and applied to the killer (No XP shared between attackers)
4. Enchanting bottles require this feature to function


# Crops.json
XP rewarded for harvesting fully-grown crops.

```json
{
  "[Category]": {
    "crops": {
      "[modid]:[crop_id]": { 
        "type": "Fixed" | "Random",
        if Fixed:
        "fixed": 0
        if Random:
        "min": 0,
        "max": 5
      }
   }
}
```
ConfigVersion: 3.0
 - **XP is only granted when a crop reaches FULL MATURITY** (final growth stage).
 - Breaking a partially-grown crop grants no XP.
 - May not work with mods like `RightClickHarvest`.


# Smelting & Cooking
XP rewarded for smelting/cooking items in furnaces/smokers/blast_furnaces.
- Configuration setup depends on the product/result, not a recipe and accepts only float values.
- All assigned to "smelting" map so keep that in mind while configuring food/items.

```json
{
  "[category]": {
    "smelting": {
      "[modid]:[item/block_id]": [float like 0.1/1.0]
      }
   }
}
```

- How It Works
1. When an item is smelted/cooked, the mod checks `xpSmeltingEnabled`
2. It looks up the product ID (result)
3. XP is stored inside the block (like vanilla) and granted to the player when item taken.


# Trading

XP granted to players and merchants (villagers) from successful trades.
- All entries are set via `"[modId]:[professionId]"` like `"minecraft:armorer"` / etc. No per level settings.
- All XP values per merchant are set via offers -> First offer always vanilla, later custom(No per trade setting).
- Since the mod is fully server-side, i couldn't figure out how to update offers at runtime so -> if `offer xp` has changed after trade, GUI closes and the offer updates. No spam allowed :)

```json
{
  "[Category]": {
    "trader": {
      "[modid]:[professionId]": {
       "playerXp": {
        "type": "Fixed" | "Random",
        if Fixed:
        "fixed": 0
        if Random:
        "min": 0,
        "max": 5
      },
       "merchantXp": {
        "type": "Fixed" | "Random",
        if Fixed:
        "fixed": 0
        if Random:
        "min": 0,
        "max": 5
      }
   }
}
```
**Player XP Mode** (`tradingPlayerXp` -> config.json):
- `"on"`: Custom XP from `Trading.json`
- `"vanilla"`: Vanilla Minecraft (3-6 XP per trade)
- `"off"`: No XP granted

**Merchant XP Mode** (`merchantXp` -> config.json):
- `"on"`: Custom XP from `Trading.json`
- `"off"`: Vanilla per offer values
- *NOTE : If you want to disable gaining XP by merchant, keep the `merchantXp` -> `"on"` and set -> `"type": "Fixed", "fixed": 0`*
- *NOTE 2 : Keep in mind that every single merchant needs to be set separately, if your modpack adds new merchants -> add them to `Trading.json` config.*


# Mending Rework

A replacement for vanilla Mending that works without XP orbs via Anvil repairs.
- Uses XP levels directly in anvil to repair the item.
- Works even if orbs are disabled.


| Setting | Default | Purpose |
|---------|---------|---------|
| `xpRepairEnabled` | `true` | Enable/disable feature |
| `durabilityPerLevel` | `100` | Durability restored per level |
| `maxAnvilRepairCost` | `40` | Max levels allowed |

- EXAMPLE:
#### Example Repairs

| Item | Damage | Levels Used | Formula |
|------|--------|------------|---------|
| Diamond Pickaxe | 1561/1562 | 16 | 1561 ÷ 100 = 15.61 → 16 levels |
| Netherite Sword | 2031/2031 | 21 | 2031 ÷ 100 = 20.31 → 21 levels |
| Diamond Chestplate | 528/528 | 6 | 528 ÷ 100 = 5.28 → 6 levels |


# XP VALUE TYPES
All XP values in the mod use one of two types:
- Random (Grants a **random value** between `min` and `max` (inclusive).)
- Fixed (Grants an **exact, consistent value** every time.)

Random Example:
```json
{
  "type": "Random",
  "min": 2,
  "max": 6
}
```

Fixed Example:
```json
{
  "type": "Fixed",
  "fixed": 5
}
```


# HOW TO DISABLE XP?
```json
{
  "orbsEnabled": false,
  "blockBreakXpEnabled": false,
  "cropXpEnabled": false,
  "entityKillXpEnabled": false,
  "xpSmeltingEnabled": false,
  "tradingXpEnabled": false
}
```

If you want to completely disable XP gaining -> even merchants:

```json
{
  "orbsEnabled": false,
  "blockBreakXpEnabled": false,
  "cropXpEnabled": false,
  "entityKillXpEnabled": false,
  "xpSmeltingEnabled": false,
  "tradingXpEnabled": true,
  "tradingPlayerXp": "off",
  "merchantXp": "on",
}
```
Then set all types of `"merchantXp"` inside `"Trading.json"` file as `"Fixed"` and values to `"fixed": 0`:
```json
...(existing code)
 "merchantXp": {
          "type": "Fixed",
          "fixed": 0
        }
}
```
This prevents gaining XP even by merchants so no further leveling-up / new offers.
Keep in mind that every single merchant needs to be set separately, if your modpack adds new merchants -> add them to `Trading.json` config.

# FAQ

**Q: Do I need to restart for config changes?**
- A: Yes. All configuration files require a restart to take effect.

**Q: Can I use decimal XP for mining?**
- A: No, only smelting supports decimal values. Mining/mob XP must be integers.

**Q: How do I prevent XP duplication?**
- A: Keep all values inside main `config.json` default, all vanilla sources are handled by default.

**Q: Do experience bottles work without entity XP enabled?**
- A: No, experience bottles are treated as entities, so they require `entityKillXpEnabled: true`.

**Q: What about modded content?**
- A: All modded blocks needs to be added to the config -> Blocks.json, even ores because the mod doesn't handle vanilla fallback. All entities should work fine and Smelting/Cooking too.
