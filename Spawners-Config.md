# spawners.yml
## Description
The spawners.yml file handles the configuration of mob spawners.

***

## Spawner Options

| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `mob-name` | The internal name of the mob that will be spawned by this spawner. | String | N/A |
| `radius` | The radius around the spawner in which mobs will be spawned.  | int | `5` |
| `y-radius` | The vertical radius around the spawner in which mobs will be spawned. | int | `2` |
| `use-timer` | Whether this mob spawner will use a timer to determine when its next spawn should take place. | boolean | true |
| `max-mobs` | The maximum number of mobs this spawner can have active at one time. | int | `2` |
| `mobs-per-spawn` | How mobs get spawned when this spawner triggers. | int | `1` |
| `cooldown` | The amount of time the spawner will wait after performing a spawn before attempting another one. | int | `15` |
| `warmup` | The amount of time it takes for the spawner to perform a spawn attempt after a player enters it's activation-range. | int | `0` |
| `check-for-players` | Whether this spawner should ensure that players are within its radius before performing a spawn attempt. | boolean | `true` |
| `leash-range` | How far away a mob can get from this spawner before it is teleported back to the spawner location. | int | `30` |
| `activation-range` | The distance that the spawner will start checking for players from. | int | `40` |


## Example

```
gummi_spawner:
  mob-name: gummi_clone
  radius: 10
  y-radius: 3
  leash-range: 40
```