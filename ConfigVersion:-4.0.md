# Configuration

- All configuration files are located in: `config/Xp Simplifier/`.
- All files are loaded once at startup so no changes allowed at runtime:

-  File Structure

| File | Purpose | Format | Reload |
|------|---------|--------|--------|
| `config.json` | Global settings & flags | JSON | Requires restart |
| `Blocks.json` | BlockID + XP values | JSON  | Requires restart |
| `Entities.json` | EntityID +  XP values | JSON | Requires restart |
| `Crops.json` | CropID + XP values | JSON | Requires restart |
| `Smelting.json` | ResultID/ProductID + XP values | JSON  | Requires restart |
| `Trading.json` | MerchantID + Trading XP values | JSON | Requires restart |
| `Breeding.json` | EntityID + XP values | JSON | Requires restart |
| `Fishing.json` | CatchID + XP values | JSON | Requires restart |
| `Grindstone.json` | EnchantmentID + XP values | JSON | Requires restart |


# Core + Main Config File
-  The core system manages global XP behavior and determines whether the source is active.
-  `"on"` modes + custom values works while `vanilla` behavior too.

- Current "ConfigVersion": "4.0"

Main config file -> `config.json`:

| Setting | Type | Default | Purpose |
|---------|------|---------|---------|
| `ConfigVersion` | - | `4.0` | Current config version |
| `orbMode` | String | `vanilla` | If `vanilla`, XP orbs spawn normally; if `simple`, orbs are prevented and XP gaining becomes simplified -> direct |
| `blockXpMode` | String | `vanilla` | **`on`** -> enables custom config values, if not in config -> default / **`vanilla`** -> default fallback for all blocks / **`off`** -> no XP granted |
| `cropXpMode` | String | `off` | **`on`** -> enables custom config values even in `"vanilla"` orbMode, if not in config -> default / **`off`** -> like vanilla, no XP granted / no "vanilla" mode since crops don't drop xp |
| `entityXpMode` | String | `vanilla` | **`on`** -> enables custom config values, if not in config -> default / **`vanilla`** -> default fallback for all killed entities / **`off`** -> no XP granted |
| `breedingXpMode` | String | `vanilla` | **`on`** -> enables custom config values based on what has been bred, if not in config -> default (1-6) / **`vanilla`** -> default fallback for all bred animals (1-6) / **`off`** -> no XP granted |
| `fishingXpMode` | String | `vanilla` | **`on`** -> enables custom config values based on CATCH_ID, if not in config -> default(1-6 / **`vanilla`** -> `"Global_Fishing"` values from `Fishing.json` are taken / **`off`** -> no XP granted |
| `grindstoneXpMode` | String | `vanilla` | **`on`** -> enables custom config values based on Enchantment_ID, if not in config -> default / **`vanilla`** -> default fallback / **`off`** -> no XP granted |
| `smeltingXpMode` | String | `vanilla` | **`"on"`** Use custom XP values from `Smelting.json` assigned to `product/result`, if not in config -> default. / **`"vanilla"`** Use vanilla Minecraft XP rules. / **`"off"`** No XP from smelting |
| `tradingPlayerXp` | String | `vanilla` | **`"on"`** Use custom XP values from `Trading.json` assigned to `"playerXp"`, if not in config -> default. / **`"vanilla"`** Use vanilla Minecraft XP rules. / **`"off"`** No XP granted to player |
| `merchantXp` | String | `vanilla` | **`"on"`** Use custom XP values from `Trading.json` assigned to `"merchantXp"`, if not in config -> default. / **`"vanilla"`** Use vanilla Minecraft XP rules. / **`off`** disable XP gaining by merchants |
| `xpRepairEnabled` | boolean | `true` | Enable/disable the mending rework anvil repair system |
| `durabilityPerLevel` | int | 100 | Durability restored per XP level |
| `maxAnvilRepairCost` | int | 40 | Maximum XP levels cap in anvil repair |



<img width="979" height="626" alt="image" src="https://github.com/user-attachments/assets/4c6a9845-b658-458d-873c-42859bd8a3b6" />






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
}
```

 - How It Works ?

1. When a block is broken, the mod checks which `blockXpMode` is active
2. If `"on"` ->  on block break -> looks up the block ID inside the `"Blocks.json"` file, if not found -> default. If `"vanilla"` -> default.
3. The XP value is retrieved and applied to the player or spawned
4. If the block is not configured, default value is used, so all modded blocks like ores should be working fine :)



# Crops.json
XP rewarded for harvesting fully-grown crops/blocks with age property.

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
}
```

- How It Works ?

1. When an entity is killed, the mod checks which `cropXpMode` is active
2. If `"on"` ->  on block break -> looks up the block ID inside the `"Crops.json"` file , if not found -> default.
3. The XP value is retrieved and applied to the player or spawned
 - **XP is only granted when a crop/block reaches FULL MATURITY** (final growth stage).
 - Works with blocks that contain `age property`, not just the CropBlocks so blocks like `"cocoa"` works.
 - Breaking a partially-grown crop/block grants no XP.
 - May not work with mods like `RightClickHarvest`.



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
}
```
 - How It Works ?

1. When an entity is killed, the mod checks which `entityXpMode` is active
2. Looks up the entity ID inside the `"Entities.json"` file , if not found -> default.
3. The XP value is retrieved and spawned or applied to the killer (No XP shared between attackers)
4. Enchanting bottles require this feature to function


# Breeding.json

XP reward for breeding entities (Animals-only/ villagers don't work).
- Entities are organized by **categories**:
```json
{
  "[Category]": {
    "breeding": {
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
}
```
 - How It Works ?

1. When an animal is bred, the mod checks which `breedingXpMode` is active
2. Looks up the entity ID inside the `"Breeding.json"` file , if not found -> default.
3. The XP value is retrieved and spawned or applied to the breeder



# Fishing.json

XP reward for fishing based on the Catch ID.
```json
{
  "[Category]": {
    "fishing": {
      "[modid]:[catch_id]": { 
        "type": "Fixed" | "Random",
        if Fixed:
        "fixed": 0
        if Random:
        "min": 0,
        "max": 5
        }
    }
  }
}
```
 - How It Works ?

1. When you reel-in the bobber, the mod checks which `fishingXpMode` is active
2. If `"on"` -> XP depends on Catch_ID inside the `Fishing.json` file, if not found -> default (1-6). If `"vanilla"` -> XP depends on `"Global_Fishing"` field inside the `Fishing.json` file. If `"off"` -> no XP spawned/granted.
3. The XP value is retrieved and spawned or applied to the fisherman


# Grindstone.json

XP reward for grinding based on the Enchantment ID.
```json
{
  "[Category]": {
    "enchantments": {
      "[modid]:[enchantment_id]": { 
        "type": "Fixed" | "Random",
        if Fixed:
        "fixed": 0
        if Random:
        "min": 0,
        "max": 5
        }
    }
  }
}
```
 - How It Works ?

1. When an enchanted items is put into grindstone, the mod checks which `grindstoneXpMode` is active
2. If `"on"` and enchanted item grinded -> looks up the enchantment IDs + level and calculates the XP, if not found -> default formula.
3. The total XP value is retrieved and spawned or applied to the player.

### Formula:
- if `"on"`:
```
n = enchantment_id(config_value * enchantment_level)
n1 + n2 + ... = totalXP
```
<img width="1652" height="268" alt="image" src="https://github.com/user-attachments/assets/d8324419-20dd-4e44-bd2f-e6ac1d22d0bf" />




# Smelting & Cooking
XP rewarded for smelting/cooking items in furnaces/smokers/blast_furnaces.
- Configuration setup depends on the product/result, not a recipe and accepts only float values.
- All defined as "smelting" map so keep that in mind while configuring food/items.

```json
{
  "[category]": {
    "smelting": {
      "[modid]:[item/block_id]": [float like 0.1/1.0]
      }
   }
}
```

- How It Works ?

1. When an item is smelted/cooked, quick check for `mode` assigned.
2. If `"on"` -> once items taken out -> looks up the product ID (result) inside the `Smelting.json`, calculates the map and spawns/grants xp (if not in config -> default). If `"vanilla"` -> default rules/values. If `"off"` -> no xp is stored inside the furnace block. 

*NOTE:* *XP stored inside the furnace block depends on the map of recipes used and all calculation happens once items taken... It means that no custom xp is persistent. If config values has been changed before block destroyed/items taken -> new values will be assigned. 


# Trading

XP granted to players and merchants (villagers) after successful trades.
- All entries are set via `"[modId]:[professionId]"` like `"minecraft:armorer"` / etc. No per level settings.
- All XP values per merchant are set via offers -> First offer always vanilla, later custom(No per trade settings).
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
  }
}
```


**Player XP Mode** (`tradingPlayerXp` -> config.json):
- `"on"`: Custom XP from `Trading.json`, if not in config -> default.
- `"vanilla"`: Vanilla Minecraft (3-6 XP per trade)
- `"off"`: No XP granted

**Merchant XP Mode** (`merchantXp` -> config.json):
- `"on"`: Custom XP from `Trading.json`, if not in config -> default.
- `"vanilla`": Default rules
- `"off"`: No xp is granted after trade (first one always vanilla)
- *NOTE : Keep in mind that every single merchant needs to be set up separately, if your modpack adds new merchants and you care about values -> add them to `Trading.json` config.*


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
  "orbMode": "simple" || "vanilla",
  "blockXpMode": "off",
  "cropXpMode": "off",
  "entityXpMode": "off",
  "breedingXpMode": "off",
  "fishingXpMode": "off",
  "grindstoneXpMode": "off",
  "smeltingXpMode": "off",
  "tradingPlayerXp": "off"

}
```

If you want to completely disable XP gaining -> even merchants:

```json
{
  "orbMode": "simple" || "vanilla",
  "blockXpMode": "off",
  "cropXpMode": "off",
  "entityXpMode": "off",
  "breedingXpMode": "off",
  "fishingXpMode": "off",
  "smeltingXpMode": "off",
  "tradingPlayerXp": "off",
  "merchantXp": "off"
}
```

This prevents gaining XP even by merchants so no further leveling-up / new offers.
Keep in mind that every single merchant needs to be set separately, if your modpack adds new merchants -> add them to `Trading.json` config.

# FAQ

**Q: Do I need to restart for config changes?**
- A: Yes. All configuration files require a restart to take effect.

**Q: Can I use decimal XP for mining?**
- A: No, only smelting supports decimal values. Blocks/Entities/Fishing/Breeding/Trading must be int (whole number).

**Q: How do I prevent XP duplication?**
- A: Since the mods supports only 2 modes -> `"simple"` and `"vanilla"`, there's no XP duplication.

**Q: What about negative values while braking blocks/killing entities?**
- A: If `"OrbMode"` -> `"simple"`, all actions (despite smelting) accept negative values so players can be punished for killing entities like villagers or so.
- Keep in mind that while setting up negative values -> `"min"` must be lower than `"max"` unless `"max"` is positive.

**Q: Do experience bottles work without entity XP enabled?**
- A: No, experience bottles are treated as entities, so they require `entityXpMode: "vanilla" || "on"`.

**Q: What about modded content?**
- A: All default/vanilla fallbacks exist, so once all options set to -> `on` || `vanilla`, all sources should work fine.
