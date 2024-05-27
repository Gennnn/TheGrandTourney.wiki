# config.yml
## Description
The main config handles the generation grid settings, default player stats, how many days before the tournament, and game start and end parameters.

***

## General Options

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `default-stats` | Contains settings for default player stats. More info below. | ConfigurationSection | See below. |
| `day-length` | Length of days in seconds during the preparation phase. | int | `600` |
| `night-length` | Length of nights in seconds during the preparation phase. | int | `300` |
| `days-before-tournament` | Controls how many days (which are a day phase followed by a night phase) occur before the preparation phase ends. | int | `3` |
| `tournament-games` | How many games will take place during the Tournament before it ends. | int | `5` |
| `auto-start-time` | The number of seconds the auto-start timer will take before checking to see if there are enough players to start. A value of 0 means the game will not automatically start. | int | `0` |
| `min-players` | The minimum number of players that will cause the auto-start timer to start the game. | int | `4` |
| `end-timer-duration` | How the server will remain open following the end of the game in ticks. | int | `300` |
| `menu-item-id` | The internal item id of the Player Menu Item. | String | `tgt_menu` | 

## Default Stats Options

All stat options should be stored in the configuration sub-section `default-stats:`

All default stats should be of data type float.

| Parameter | Description | Default |
| --- | --- | --- |
| `health` | Sets the default base health. | `100` |
| `defense` | Sets the default base defense. | `0` |
| `strength` | Sets the default base strength. | `0` |
| `crit-damage` | Sets the default base crit-damage. | `50` |
| `speed` | Sets the default base speed. | `100` |
| `crit-chance` | Sets the default base crit-chance. | `30` |
| `stamina` | Sets the default base stamina. | `100` |
| `ability-damage` | Sets the default base  | `0` |
| `health-regen` | Sets the default base health regen. | `100` |
| `stamina-regen` | Sets the default base stamina regen. | `0` |
| `fishing-speed` | Sets the default base fishing speed. | `0` |
| `lure` | Sets the default base lure. | `0` |
| `vigor` | Sets the default base vigor. | `0` |
| `mining-fortune` | Sets the default base mining fortune. | `0` |
| `foraging-fortune` | Sets the default base foraging fortune. | `0` |
| `farming-fortune` | Sets the default base farming fortune. | `0` |
| `focus` | Sets the default base focus. | `0` |
| `luck` | Sets the default base luck.  | `0` |
| `dosh` | Sets the default starting Dosh in a player's purse.  | `0` |

## Grid Options

Grid options are stored in the main config section, they've just been separated into their own section for convenience.

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `blacklisted-cells` | A list of cells that will be ignored during generation. | String List | `N/A` |
| `side-roads-per-district` | The number of side roads generated inside each city. | int | `4` |
| `side-roads-noise-scale` | A factor used when creating the noise map used in side road mapping. A lower number means less erratic roads. | float | `0.09` |
| `back-roads-per-district` | The number of back roads generated inside each city. | int | `10` |
| `back-roads-noise-scale` | A factor used when creating the noise map used in back road mapping. A lower number means less erratic roads. | float | `0.11` |
| `rivers` | Controls the number of rivers generated in the map. | int | `5` |
| `rivers-noise-scale` | A factor used when creating the noise map used in river mapping. A lower number means less erratic rivers. | float | `0.07` |
| `map-size` | The map width and height, in cells. | int | `200` |
| `start-x` | The x-coordinate that the map will use as it's bottom-left point when generating. THIS HAS ONLY EVER BEEN USED WITH X REMAINING POSITIVE OVER THE ENTIRE MAP. I WOULD RECOMMEND KEEPING IT THAT WAY. | double | `12.0` |
| `start-y` | The y-coordinate that the map will use as it's bottom-left point when generating. | double | `64.0` |
| `start-z` | The z-coordinate that the map will use as it's bottom-left point when generating. THIS HAS ONLY EVER BEEN USED WITH Z REMAINING NEAGTIVE OVER THE ENTIRE MAP. I WOULD RECOMMEND KEEPING IT THAT WAY. | double | `-13.0` |
| `ocean-fishing-min-x` | The minimum x-coordinate before any fishing in water will draw from the ocean fishing-zone. | int | `0` |
| `ocean-fishing-max-x` | The maximum x-coordinate before any fishing in water will draw from the ocean fishing-zone. | int | `640` |
| `ocean-fishing-min-z` | The minimum z-coordinate before any fishing in water will draw from the ocean fishing-zone. | int | `-46` |
| `ocean-fishing-max-z` | The maximum z-coordinate before any fishing in water will draw from the ocean fishing-zone. | int | `-960` |

### Formatting cell black-lists
Entries should be added under `blacklisted-cells` like so:

```
blacklisted-cells:
    - entry1
    - entry2
    - entry3
    - (and so on...)

```

Valid ways to format are as follows:

* Use x,z to blacklist a cell at the given coordinate.

* You can append \> (greater than) or \< (less than) to the front of either or both coordinates to get all cells that are greater/less than that value.
```
- <10,5
- 8,>190
- >10,<10
```
* You can also use x/z = [an integer] to blacklist all cells at the specified x or z coordinate.
```
- z = 64
- x = 1
```

## Example

```
default-stats:
    health: 100
    defense: 0
    damage: 0
    crit-damage: 50
    speed: 100
    crit-chance: 30
    stamina: 100
    ability-damage: 0
    health-regen: 100 
    stamina-regen: 0
    fishing-speed: 0
    lure: 0

day-length: 600
night-length: 300
days-before-tournament: 3
tournament-games: 10
auto-start-time: 90
min-players: 4
end-timer-duration: 400
menu-item-id: tgt_menu
    
blacklisted-cells:
    - z = 64
side-roads-per-district: 4
side-roads-noise-scale: 0.09
back-roads-per-district: 10
back-roads-noise-scale: 0.11
rivers: 5
rivers-noise-scale: 0.07
map-size: 200
start-x: 12
start-y: 64
start-z: -13
ocean-fishing-min-x: 11
ocean-fishing-min-z: -1012
ocean-fishing-max-x: 1012
ocean-fishing-max-z: -11
```





