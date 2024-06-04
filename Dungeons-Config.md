# dungeons.yml
## Description
The dungeons.yml file handles the configuration of dungeons and their rooms, rewards, keys, as well as other miscellaneous data.

***

## Dungeon Options

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `key` | Internal name for the [item](https://github.com/Gennnn/TheGrandTourney/wiki/Items-Config) that acts as a key to the front door of this dungeon. | String | N/A |
| `door-material` | Material name for the block that will make up the front door of this dungeon.  | String (Material) | `obsidian` |
| `enter-text` | Text that will appear in front of the door to indicate what a player needs for the door to open. Supports color codes using '&' | String | N/A |
| `open-radius` | How close a player must be standing to the door with the key item in their inventory for the door to open. | int | `5` |
| `rooms` | Section that contains the different rooms that make up this dungeon. | See below | N/A |

## Room Options

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `goal` | Defines what type of room this is. Valid options are `thru`, `collection`, and `slayer`. | String | `thru` |
| `to-progress` | The internal name of the [item](https://github.com/Gennnn/TheGrandTourney/wiki/Items-Config) or [mob](https://github.com/Gennnn/TheGrandTourney/wiki/Mobs-Config) that counts towards this room's `quantity` counter to unlock the door. | String | N/A |
| `quantity` | The number of items that a player needs to collect, or monsters they need to slay, in order to progress to unlock the door to the next room. | int | `1` |
| `prevent-abilities` | Whether item abilities should be disabled in this room. | boolean | `false` |
| `door-closed-by-default` | Determines whether the door will be closed by default. Only usable on `thru` rooms. | boolean | `true` |
| `door-material` | Material name for the block that will make up the door out of this room. | String (Material) | `obsidian` |
| `goal-text` | The text that will be displayed in front of the door to indicate to players what they should do to unlock the door to the next room. | String | N/A |
| `reward-chest` | Section that contains information about the reward-chest for this room. | See below | N/A |

## Reward Chest Options

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `base-material` | Block used for the bottom and top parts of the reward chest stand. | String (Material) | `stone_slab` |
| `mid-material` | Block used for the middle part of the reward chest stand. | String (Material) | `stone_bricks` |
| `texture` | Texture of the head used for the chest as a Base64 string. | String | `eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZDliMjk4M2MwMWI4ZGE3ZGMxYzBmMTJkMDJjNGFiMjBjZDhlNjg3NWU4ZGY2OWVhZTJhODY3YmFlZTYyMzZkNCJ9fX0=` |
| `particle` | Particle used for chest floating and opening animations. | String (Particle) | `cloud` |
| `particle-count` | Number of particles used. | int | `1` |
| `rewards` | The drop-table used for rewards when a player opens this chest. | DropTable Section | N/A |

## Example

```
test-dungeon:
  key: test_dungeon_key
  door-material: cobblestone
  enter-text: "&7Requires &9Test Dungeon Key &7to enter."
  rooms:
    room1:
        goal: slayer
        to-progress: GummiClone
        quantity: 5
    room2:
        goal: collection
        to-progress: coal
        quantity: 3
    room3:
        goal: thru
        reward-chest:
            particle: witchmagic
            particle-count: 5
            base-material: nether_brick_slab
            mid-material: obsidian
            texture: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjU0NGIwOWQ1NTljZWJiNDA2YjcyMjcwMGYzYmQzN2NiMTZkMjhkMmY2ODE0YjU4M2M2NDI3MDA4NGJjNjhiMyJ9fX0=
            rewards:
                giant_sword:
                    item: giant_sword
                    quantity: 1
                xp:
                    type: combat
                    quantity: 150
                money:
                    quantity: 500
                oak_log:
                    quantity: 24-30
                    item: oak_log
```





