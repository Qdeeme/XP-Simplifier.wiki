### The core system manages global XP behavior and determines whether the mod is active.

### Current "ConfigVersion": "2.0"

Main config file -> `config.json`:

| Setting | Type | Default | Purpose |
|---------|------|---------|---------|
| `orbsEnabled` | boolean | `false` | If `true`, XP orbs spawn normally; if `false`, orbs are prevented. Keep it `false` to avoid XP duplication/bugs/etc. |
| `blockBreakXpEnabled` | boolean | `true` | Enable/disable XP from breaking blocks |
| `entityKillXpEnabled` | boolean | `true` | Enable/disable XP from killing entities |
| `xpSmeltingEnabled` | boolean | `true` | Enable/disable XP from smelting/cooking |
| `tradingXpEnabled` | boolean | `true` | Enable/disable XP from trading with merchants |
| `tradingPlayerXp` | String | on | **`"on"`** Use custom mod XP values from `Trading.json` assigned to `"playerXp"`. / **`"vanilla"`** Use vanilla Minecraft XP rules. / **`"off"`** No XP granted to player |
| `merchantXp` | String | on | **`"on"`** Use custom mod XP values from `Trading.json` assigned to `"merchantXp"`. / **`"off"`** Use vanilla Minecraft XP rules. If you want to cancel the XP gaining by merchants, set `Fixed` values as `0` inside `Trading.json` file |
| `xpRepairEnabled` | boolean | `true` | Enable/disable the mending rework anvil repair system |
| `durabilityPerLevel` | int | 100 | Durability restored per XP level |
| `maxAnvilRepairCost` | int | 40 | Maximum XP levels cap in anvil repair |

<img width="958" height="511" alt="image" src="https://github.com/user-attachments/assets/0a36b000-8863-4958-8d66-eab53a2a6737" />

**Configuration files** in `config/Xp Simplifier/` (JSON format)
