With thirst on, a row of **water droplets** appears just above the hunger bar. Keep it topped up by drinking.

## How it drains

- A full bar lasts about **15 minutes** of normal play.
- It drains **twice as fast while sprinting**.
- It drains **1.5 times as fast in hot places**: deserts, badlands, savannas and the Nether.
- Creative and spectator players never get thirsty. In **Peaceful** the bar refills on its own.
- You respawn with a full bar.

The speed can be changed with `thirst_drain_percent` in the [[Configuration]].

## Dehydration

When the bar is empty you take **half a heart of damage every 4 seconds**, following the same rules as starving:

| Difficulty | Dehydration stops at |
|---|---|
| Easy | 5 hearts |
| Normal | Half a heart |
| Hard | It can kill you ("died of thirst") |

When the bar is nearly empty, the droplets shake.

## Drinks

| Item | How to get it | Thirst restored |
|---|---|---|
| **Wooden Cup** | 4 planks in a `# #` / `# #` shape (makes 2) | Empty; use it on water |
| **Cup of Water** | Use a Wooden Cup on any water (the water stays) | 5, but 30% chance of Hunger |
| **Purified Water** | Smelt a Cup of Water (or cook it on a campfire) | 8 |
| **Apple Juice** | 2 Apples + Sugar + Wooden Cup | 10, plus 2 hunger |
| Water Bottle | Vanilla | 5, but 30% chance of Hunger |
| Milk Bucket | Vanilla | 6 |
| Honey Bottle / other potions | Vanilla | 3 |
| Soups and stews | Mushroom stew, beetroot soup, rabbit stew, suspicious stew, Tomato Soup, Chicken Soup, Chicken Noodle Soup | 4 |
| Beef Stew | See [[Foods]] | 3 |
| Melon Slice | Vanilla | 2 |
| Apples, berries, Tomatoes, Lettuce | | 1 |

Item tooltips show how much thirst each one restores. Drinks in cups stack to 16 and give the cup back when you drink
them.

**Dirty water:** unpurified water (cups of water and water bottles) has a 30% chance to give you Hunger for 30
seconds. Boil it in a furnace or on a campfire first, or turn this off with `dirty_water` in the [[Configuration]].

Thirst can be turned off entirely in the [[Configuration]]; on a server, the server's setting decides.
