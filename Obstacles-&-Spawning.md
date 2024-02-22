## Obstacles

An obstacle is a scene that can be spawned in the game. It is a generic type and it can be anything from a simple cube to a complex level.

### Signals

| Signal | Parameters | Description |
| ------ | ---------- | ----------- |
| `obstacle_passed` | `points` | Emitted when the player has passed the obstacle. |
| `obstacle_failed` | `void` | Emitted when the player has failed the obstacle. |
| `obstacle_progress` | `progress_percent` | Emitted when the player has made progress in the obstacle. |
| `obstacle_spawn_complete` | `void` | Emitted when the obstacle has cleared space for the next one. |

### Properties

| Property | Type | Description |
| -------- | ---- | ----------- |
| `speed` | `float` | The speed at which the obstacle moves. |
| `points` | `int` | The points that the obstacle is worth. |
| `obstacle_list` | `Array<Obstacles>` | A list of obstacles that can be spawned after this one. |
| `tail_collider` | `Area2D` | The collider used to trigger next obstacle / cleanup |

### Tail Detectors

Obstacle scenes will have an invisible trigger box furthest to the right of the obstacle. We will use this box to check if the obstacle has either cleared the screen or completely spawned on screen.

![image](https://github.com/RGonzalezTech/SpaceTap/assets/13375474/b1cc8b22-e572-45a7-a8c3-4b1b854f49bd)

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