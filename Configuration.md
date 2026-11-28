Food depreciation ([[Diminishing Returns]] and [[Food Spoilage]]) can be controlled two ways: per world with game
rules, or for all new worlds in the config file. The [optional features](#optional-features) are switched on and off in
the config file.

## Game rules (per world)

Change these with `/gamerule` in a world (needs cheats or operator), or under **Player** in the
**Edit Game Rules** screen when creating a world.

| Game rule | Default | What it does |
|---|---|---|
| `plateful:diminishing_returns` | `true` | Repeated foods restore less |
| `plateful:repeat_penalty_percent` | `25` | How much less a food restores per recent repeat (0-100) |
| `plateful:food_spoilage` | `true` | Carried food goes stale and rots |
| `plateful:food_spoil_days` | `10` | In-game days until food rots (1-1000) |

Examples:

```
/gamerule plateful:food_spoilage false
/gamerule plateful:repeat_penalty_percent 10
/gamerule plateful:food_spoil_days 30
```

## Config file (all new worlds)

`config/plateful.json` is created the first time the game starts. It sets the default value of each game rule above
for **new worlds**, plus a few settings that apply everywhere. Restart the game after editing it.

```json
{
  "diminishing_returns": true,
  "repeat_penalty_percent": 25,
  "minimum_percent": 25,
  "meals_remembered": 6,
  "food_spoilage": true,
  "food_spoil_days": 10,
  "vanilla_food_spoils": false,
  "apple_trees": true,
  "apple_tree_rarity": 32,
  "golden_apple_tree_rarity": 600,
  "enchanted_golden_apple_tree_rarity": 3000,
  "tiered_apples": true,
  "thirst": true,
  "thirst_drain_percent": 100,
  "dirty_water": true,
  "crop_mutations": true,
  "mutation_chance_percent": 10,
  "crossbreed_chance_percent": 30,
  "irrigation": true,
  "sprinkler_radius": 4,
  "sprinkler_growth_percent": 100
}
```

| Setting | Default | What it does |
|---|---|---|
| `diminishing_returns` | `true` | Default for the `plateful:diminishing_returns` game rule |
| `repeat_penalty_percent` | `25` | Default for `plateful:repeat_penalty_percent` |
| `minimum_percent` | `25` | The lowest a repeated food can drop to |
| `meals_remembered` | `6` | How many recent meals count towards the repeat penalty |
| `food_spoilage` | `true` | Default for the `plateful:food_spoilage` game rule |
| `food_spoil_days` | `10` | Default for `plateful:food_spoil_days` |
| `vanilla_food_spoils` | `false` | Whether vanilla food spoils too |

## Optional features

These are also in `config/plateful.json`. Set a feature to `false` to turn it off: its items leave the creative tab and
its recipes are removed, but the items still exist, so worlds that already have them keep working. On a server, the
**server's** file decides. Restart the game after editing.

| Setting | Default | What it does |
|---|---|---|
| `apple_trees` | `true` | [[Apple Trees]] generate in new chunks |
| `apple_tree_rarity` | `32` | About 1 apple tree per this many suitable chunks (bigger = rarer) |
| `golden_apple_tree_rarity` | `600` | The same, for golden apple trees |
| `enchanted_golden_apple_tree_rarity` | `3000` | The same, for enchanted golden apple trees |
| `tiered_apples` | `true` | [[Tiered Apples]]: iron, diamond and emerald apples |
| `thirst` | `true` | The [[Thirst]] bar, cups and drinks |
| `thirst_drain_percent` | `100` | How fast thirst drains (50 = half as fast, 200 = twice as fast) |
| `dirty_water` | `true` | Unpurified water can give Hunger |
| `crop_mutations` | `true` | [[Crop Mutations]] and Mutagen |
| `mutation_chance_percent` | `10` | Chance a ripening plant next to a ripe one of its kind gains a new mutation |
| `crossbreed_chance_percent` | `30` | Chance it picks up a ripe neighbour's mutations |
| `irrigation` | `true` | [[Irrigation]]: sprinklers |
| `sprinkler_radius` | `4` | How many blocks a sprinkler reaches in each direction (1-8) |
| `sprinkler_growth_percent` | `100` | Extra crop growth near a sprinkler (100 = about twice as fast, 0 = only keeps farmland wet) |

Apple tree rarity only affects chunks generated after the change.

Lines starting with `_` in the file are just explanations and can be ignored. Changing the file doesn't change worlds
that already exist; use `/gamerule` for those.
