### [WateringPedestal](scripts/objects/events/WateringPedestal.lua)
![alt text](https://github.com/AstralButOnGitHub/Chapter-5-Lib/blob/main/README-Images/WateringPedestal.png)

Holds a WateringCan.

| Property | Type | Default | Values | Description |
|-|-|-|-|-|
| `cutscene` | `string` | `nil` | `any` | `Plays this cutscene when interacted.` |
| `wide` | `boolean` | `false` | `true, false` | `Enables the wide variant.` |
| `can` | `string` | `"small"` | `"small", "medium", "large", "dog"` | `desc.` |
| `watering_size` | `table(int, int)` | `{1, 1}` | `any` | `The can's watering size.` |

### [WaterableFlower](scripts/objects/events/waterable/WaterableFlower.lua)
![alt text](https://github.com/AstralButOnGitHub/Chapter-5-Lib/blob/main/README-Images/WaterableFlower.png)

Grows when watered.

(Can be cut with WanderingScissors)

Behaviour types:
- Green: needs to be watered (Kindness)
- Blue: regrows fast (Integrity)
- Purple: regrows slow (Perserverence)
- Yellow: does nothing (Justice)

| Property | Type | Default | Values | Description |
|-|-|-|-|-|
| `color` | `string` | `"purple"` | `"green", "blue", "purple", "yellow"` | `Changes behaviour.` |
| `color_RGB` | `table(int, int, int)` | `nil(?)` | `any` | `Particle color.` |
| `bloom_state` | `int` | `1` | `1, 2, 3` | `The current growth state.` |

### [WaterableFlowerSmall](scripts/objects/events/waterable/WaterableFlowerSmall.lua)
![alt text](https://github.com/AstralButOnGitHub/Chapter-5-Lib/blob/main/README-Images/WaterableFlowerSmall.png)

Grows when watered.

| Property | Type | Default | Values | Description |
|-|-|-|-|-|
| `color` | `string` | `"purple"` | `"black", "blue", "brown", "purple", "red", "white", "yellow"` | `Visual color.` |
| `bloom_state` | `int` | `1` | `1, 2, 3` | `The current growth state.` |

### [WanderingScissors](scripts/objects/events/WanderingScissors.lua)
![alt text](https://github.com/AstralButOnGitHub/Chapter-5-Lib/blob/main/README-Images/WanderingScissors.png)

Cuts flowers by turning clockwise until it finds one.

| Property | Type | Default | Values | Description |
|-|-|-|-|-|
| `can_rotate` | `boolean` | `true` | `true, false` | `Allows turning.` |
| `always_move` | `boolean` | `true` | `true, false` | `Always moves in current direction.` |
| `moving_battlezone` | `boolean` | `true` | `true, false` | `Should enable a BattleZone when nearby.` |
| `direction` | `string` | `"right"` | `"up", "right", "down", "left"` | `The starting direction.` |
| `speed` | `float` | `6.5` | `any` | `The movement speed.` |
| `cut_sound` | `string` | `"board_lift"` | `any sound` | `The cutting sound.` |

**Anything shown or said here may change. If you believe any information here is outdated or incorrect, please make an Issue!**