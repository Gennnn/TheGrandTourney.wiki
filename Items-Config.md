# items.yml
## Description
The items.yml file handles the configuration of items and their abilities.

***

## Item Options

The internal name of an item is the title of its Configuration Section.

Example:
```
cool_apple:
    item: apple
    display-name: "Cool Apple"
    rarity: rare
```

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `item` | Minecraft item that is used for this item. | String (Minecraft Material) | `apple` |
| `rarity` | Rarity of this item. Valid options are `COMMON`, `UNCOMMON`, `RARE`, `EPIC`, and `LEGENDARY`.  | String | `COMMON` |
| `display-name` | Display name of the item. Supports alternate color codes using '&'. | String | value of `name` |
| `stat-block` | The top portion of an item's lore. Stores any stat changes the item makes. Refer to Lore Sections for more information. | String List | N/A |
| `ability-block` | The bottom portion of an item's lore. Can be used to store the ability information, as well as an other text. Refer to Lore Sections for more information. | String List | N/A |
| `consumable` | Determines whether this item is consumed upon one of its spells being cast. | boolean | `false` |
| `category` | The type that is displayed on the bottom of this item's lore. Also has some special properties noted in the Special Categories section. | String | N/A |
| `spell` | The internal name of the MagicSpells spell that this item casts using right-click. | String | N/A |
| `lclick-spell` | The internal name of the MagicSpells spell that this item casts using left-click. | String | N/A |
| `activate-spell` | The internal name of the MagicSpells spell that this casts using the swap-offhand button. | String | N/A |
| `bronze-scaling` | The multiplier applied to all stats when this item is of bronze quality. | float | `1.1` |
| `silver-scaling` | The multiplier applied to all stats when this item is of silver quality. | float | `1.2` |
| `gold-scaling` | The multiplier applied to all stats when this item is of gold quality. | float | `1.3` |
| `sell-price` | The amount of Dosh this item will be sold for to shops. If this item has quality, the sell-price will be multiplied by the scaling multiplier for the respective tier. | float | `1.0` |
| `unique` | Determines whether this item will be assigned a UUID, making it unstackable. | boolean | false |
| `enchanted` | Determines whether this item will have the enchant glint. | boolean | `false` |
| `ability-scaling` | Sets the factor that a player's Vigor stat will affect ability damage. | float | `0.2` |
| type-requirement | The skill type that is required to use this item. Refer to [Skills](https://github.com/Gennnn/TheGrandTourney/wiki/Skills) for valid names. | String | N/A |
| level-requirement | The level that a player must have of the specified skill type to use this item. | int | `1` |
| color | The color used for this item, using hexadecimal format. Only applies to leather armor and potions. | String | N/A |
| head-texture | The texture used for this item, as a Base64 texture String. Only applies to player heads. | String | N/A | 
| `accessory` | Whether this item can be placed in the accessory pouch. | boolean | `false` |
| `recipe` | ConfigurationSection containing the details for the crafting recipe for this item. | See Recipes. | N/A |

## Recipes

The internal name of a is defined as it's parent item's internal name, plus " recipe".

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `name` | The display name of this recipe. | String | N/A |
| `type` | Defines the crafting skill that will be used to create this item. Valid options are the names of any [Crafting Skills](https://github.com/Gennnn/TheGrandTourney/wiki/Skills#crafting-skills). | String | N/A |
| `time-limit` | The time limit before the player will fail this craft in seconds. | int | `60` |
| `crafting-score` | The total amount of crafting score needed to complete this craft. For more information on crafting score, refer to Crafts. | int | `100` |
| `crafting-score-per-task` | The amount of crafting score to complete each task during the craft. Should be a factor of crafting score for best results. | int | `20` |
| `gold-threshold` | The amount of time the player must finish within to receive a gold quality rating. | int | `15` |
| `silver-threshold` | The amount of time the player must finish within to receive a silver quality rating. | int | `25` |
| `bronze-threshold` | The amount of time the player must finish within to receive a bronze quality rating. | int | `40` |
| `level-required` | The level required of this recipe's skill `type` to initiate this craft. | int | `1` |
| `components` | The internal name and quantity of items that are consumed when making this craft. Format is: `[item name] [quantity]` | String List | N/A |


## Lore Sections

Item Lore is divided into two sections, the `stat-block` section, and the `ability-block` section.

### Stat Block
The stat block section is used for all simple stat modifications by having the item equipped. Stat changes should be formatted as `[Stat Name]: (+/-)[Value]`. An example of a valid stat String is `&7Strength: &a+20` or `&7Speed: &c-10`

### Ability Block
The ability block is used to store any information about the item including flavor text and details about abilities. You can use `%ad:[base damage]` to have the amount of damage that is caused by a weapon's ability update based on ability damage scaling. An example would be `%ad:100`, which would display as `100 Damage` by default.


## Example

```
dwarven_runeblade:
  item: diamond_sword
  rarity: rare
  name: "Dwarven Runeblade"
  stat-block:
    - "&7Damage: &a+15"
    - "&7Strength: &a+30"
    - "&7Crit Chance: &a+10%"
  category: shortsword
```





