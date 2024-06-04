# ores.yml
## Description
The ores.yml file handles the configuration of ores and their drops.

***

## Ore Options

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `resource` | The name of the Minecraft Material that will be used for this ore's display. | String (Minecraft Material) | `apple` |
| `type` | The type of ore vein that this is. Determines the model used. Valid options are `SMALL`, `LARGE`, `CRYSTAL`, and `LARGE_CRYSTAL`. | String | `SMALL` |
| `health` | The amount of health that for this ore. | float | `100` |
| `stamina-cost` | The amount of stamina drained from the player every time they hit this ore. | int | `10` |
| `regen-rate` | The amount of health this ore will regenerate every two seconds. | int | `2` |
| `defense` | The amount of defense this ore will have. | int | `10` |
| `display-name` | The name displayed on the nameplate for this ore. Supports color codes using '&'. | String | N/A |
| `crit-point-regen-time` | The amount of time it takes for the critical point of this ore to change after being struck. | int | `15` |
| `drops` | The drop table that is pulled from when this ore is destroyed. | DropTable Section | N/A |

## Example

```
coal_ore:
  resource: coal_ore
  type: small
  drop: coal
  health: 100
  regen-time: 20
```





