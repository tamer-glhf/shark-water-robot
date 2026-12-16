# 3. Control logic

This is the logic implemented in the website simulation ([docs/index.html](../docs/index.html)). It is the reference for the robot's future firmware, not a description of firmware that already runs on the prototype.

## State machine

```mermaid
stateDiagram-v2
  [*] --> Sweeping
  Sweeping --> GoingToLitter: litter in sensor range and own sector
  GoingToLitter --> Collecting: litter reached
  Collecting --> Sweeping: space left in cage
  Collecting --> Returning: cage full
  Returning --> Unloading: at base
  Unloading --> Sweeping: cage empty
  Sweeping --> Fault
  GoingToLitter --> Fault
  Fault --> Sweeping: repaired
```

## Sweeping

Each sector is covered in parallel lanes, left to right and then right to left. At the end of the last lane the robot runs the route in reverse.

For a full pass without gaps, lane spacing must not exceed the width the robot covers:

```text
lane spacing ≤ 2 · sensor radius
```

## Choosing a target

The robot picks the nearest litter item that is inside its sensor range, inside its own sector and not already claimed by another robot. Claiming prevents two robots from chasing the same item.

## Fault handling

1. The failed robot releases its target.
2. The neighbour with the closest sector takes over its sector. If two are equally close, the one with the emptier cage is chosen.
3. The neighbour sweeps both sectors until the robot is repaired.

## Simulation parameters

Distances are in map units, on a map 1000 × 560 units. They are not metres.

| Parameter | Value |
| --- | --- |
| Robots | 4 by default, adjustable from 2 to 6 |
| Cage capacity | 5 items |
| Sensor radius | 64 units |
| Lane spacing | 48 units |
| Sweeping speed | 46 units/s |
| Speed when approaching litter | 85% of sweeping speed |
| Speed when returning to base | 110% of sweeping speed |
| Collecting time | 0.7 s |
| Unloading time | 1.8 s |

## What the simulation leaves out

Wind, waves, battery life, sensor errors, radio loss and wrong AI classifications. Results on real water will be worse than in the simulation.
