# schematics.yml
## Description
The schematics.yml file handles the configuration of schematics and their dimensions, linked schematics, districts, and other options.

***

## Schematic Options

The internal name of a schematic is the title of its Configuration Section.

Example:
```
test_schematic:
    schematic-name: some_building
    x-size: 5
    z-size: 4
```
In the above example, the internal name of the schematic is `test_schematic`, while the schematic file and schematic contents file that this schematic will pull from is `some_building`.


| Parameter | Description | Data Type | Default |
| --- | --- | --- | --- |
| `schematic-name` | Name of the schematic file that this schematic utilizes. | String | N/A |
| `linked-schematic` | Internal name of the schematic that this schematic is a parent of.  | String | N/A |
| `name` | Display name of the schematic. Supports alternate color codes using '&'. | String | value of `schematic-name` |
| `x-size` | How wide the schematic is, in cells. | int | `1` |
| `z-size` | How deep the schematic is, in cells. | int | `1` |
| `district` | The district that this schematic will generate in. Valid options are `a`, `f`, `p`,`s`, and `o`. | String | N/A |
| `repeatable` | Determines whether this schematic will be able to paste in multiple times. Not recommended for any schematics that have NPCs. | boolean | `false` |
| `omnidirectional` | Determines whether this schematic has an intended facing, or whether it can be pasted in any direction. Omnidirectional schematics also do not have to be pasted next to roads. | boolean | false |
| `blacklisted-cells` | Defines cells that this schematic cannot generate inside of. For more info regarding formatting, refer to [Grid Options](https://github.com/Gennnn/TheGrandTourney/wiki/Main-Config#formatting-cell-black-lists). | String List | N/A |
| `road-tier` | Used for road schematics. Valid values are `BACKROAD`, `NORMAL`, and `HIGHWAY` | String | `NORMAL` |
| `road-type` | Used for road and river schematics. Defines what connection conditions this schematic will be pasted under. Valid values are `UNI`, `CURVE`, `STRAIGHT`, `TRI`, and `QUAD`. For more information, refer to Rivers and Roads. | String | `UNI` |

When configuring, there are four different sections that schematics can be placed under. These are:
* `main-schematics`
  * Used for all schematics that are not linked (the child of another schematic), roads, or rivers. Does not use the `road-tier` or `road-type` params.
* `linked-schematics`
  * Used for linked schematics (children of main schematics that only generate when it's parent is generated). Does not use the `road-tier` or `road-type` params.
* `road-schematics`
  * Used for schematics that will generate in cells that are designated as roads. All road schematics should fit inside one Cell (5x5 blocks). Does not use `x-size`, `z-size`, `repeatable`, `omnidirectional`, `linked-schematic`, or `blacklisted-cells` params.
* `river-schematics`
  * Used for schematics that generate in cells that are designated as rivers. All river schematics should fit inside one Cell (5x5 blocks). Does not use `x-size`, `z-size`, `repeatable`, `omnidirectional`, `linked-schematic`, `road-tier`, or `blacklisted-cells` params.



## Example

```
main-schematics:
    pond:
        schematic-name: test_pond
        name: Pond
        x-size: 2
        z-size: 3
        district: p
        repeatable: false
    tailoring-house:
        schematic-name: tailoring_house
        name: &bTailor Guy's House
        x-size: 4
        z-size: 4
        district: s
        repeatable: false
        linked-schematic: pjhouse
    blacksmith-house:
        schematic-name: blacksmith_house
        name: &cBlacksmith Barry's House
        x-size: 8
        z-size: 6
        district: p
        repeatable: false

linked-schematics:
    pjhouse:
        schematic-name: pjhouse
        name: "&ePJ's House"
        x-size: 4
        z-size: 4
        district: p
        repeatable: false

road-schematics:
    aristocracy_backroad_uni:
        schematic-name: aristocracy_backroad_uni
        x-size: 1
        z-size: 1
        district: a
        road-tier: backroad
        road-type: uni
    farm_normal_tri:
        schematic-name: farm_backroad_tri
        x-size: 1
        z-size: 1
        district: f
        road-tier: normal
        road-type: tri

river-schematics:
    river_f_uni:
        schematic-name: river_uni
        x-size: 1
        z-size: 1
        district: f
        road-type: uni
    river_p_curve:
        schematic-name: river_curve
        x-size: 1
        z-size: 1
        district: p
        road-type: curve
```





