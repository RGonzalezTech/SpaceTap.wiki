## Obstacles

An obstacle is a scene that can be spawned in the game. It is a generic type and it can be anything from a simple cube to a complex level. Generally speaking, obstacles are also paired with point claiming areas.

### Signals

| Signal | Parameters | Description |
| ------ | ---------- | ----------- |
| `obstacle_passed` | `void` | Emitted when the player has passed the obstacle and we can remove it. |
| `obstacle_spawned` | `void` | Emitted when the obstacle has cleared space for the next one. |

### Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| `following_obstacles` | `Array<Obstacles>` | A list of obstacles that can be spawned after this one. |

## Point Claims

These are `Area2D` nodes that are worth points. When the player exits the area, it attempts to claim the point. The return `int` will determine how many points the player has earned (0 or more).

### Properties

| Name | Type | Description |
| ---- | ---- | ----------- |
| `points` | `int` | value of the point |

### Signals

| Signal | Parameters | Description |
| ------ | ---------- | ----------- |
| `claimed` | `void` | When the point has been claimed by the player. |

### Methods

| Name | Params | Return | Description |
| ---- | ------ | ------ | ----------- |
| `claim` | `()` | `int` | Number of points granted. |

## Obstacle Spawner

This is a node that accepts a list of obstacles that can be spawned.
It will spawn the obstacles at a given rate and position. The obstacles will be spawned in a random order.

When the obstacle that was spawned has prepared the space for the next one, it will emit the `obstacle_spawn_complete` signal. We can then select a random obstacle from it's obstacle list and spawn it. If the obstacle list is empty, we can spawn the next obstacle from the spawner's default list.

### Signals

| Signal | Parameters | Description |
| ------ | ---------- | ----------- |
| `obstacle_spawned` | `obstacle` | Emitted when an obstacle has been spawned. |
| `obstacle_cleared` | `points` | Emitted when an obstacle has been cleared. |
| `obstacle_failed` | `void` | Emitted when an obstacle has been failed. |
| `obstacle_progress` | `progress_percent` | Emitted when an obstacle has been progressed. |