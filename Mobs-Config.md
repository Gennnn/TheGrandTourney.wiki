# mobs.yml
## Description
The mobs.yml file handles the configuration of mobs. Most actual settings for mobs are performed by editing their respective MythicMobs file.

***

The internal name of a Mob (the name of its ConfigurationSection) MUST be the same as it's internal name registered in MythicMobs. Failure to do so will prevent the mob from loading properly.

## Mob Options

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `display-name` | The name that will appear on the nameplate of the mob. Supports color codes using '&'. | String | N/A |
| `level` | Sets the level displayed on the nametag for this mob. Purely cosmetic.  | int | `1` |
| `defense` | Sets the mob's defense stat, which affects incoming damage. | int | `5` |
| `drops` | The drop table that will be used to calculate rewards when this mob is killed. | DropTable section | N/A |

## Example

```
gummi_clone:
    display-name: "&cGummi Clone"
    level: 5
    defense: 25
```