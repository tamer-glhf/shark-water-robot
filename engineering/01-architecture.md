# 1. System architecture

SHARK replaces one large clean-up vessel with several small robots. If one stops, the others keep working.

## Modules of one robot

```mermaid
flowchart LR
  US[Ultrasonic sensing] --> CTRL[Controller]
  CAM[Camera and AI module] -.-> CTRL
  WQ[Water-quality sensors] -.-> CTRL
  BAT[Battery] --> CTRL
  CTRL --> PROP[Propulsion]
  CTRL --> SERVO[Servo] --> LINK[Linkage] --> FLAP[Flap]
  FLAP --> CAGE[Collection cage]
  CTRL <-.-> BASE[Base station]
```

Dotted lines are planned connections.

| Module | Function |
| --- | --- |
| Propulsion | Moves and steers the robot inside its sector |
| Ultrasonic sensing | Measures distance to objects ahead |
| Camera and AI | Recognizes the type of litter (planned) |
| Water-quality sensors | Record the condition of the water (planned) |
| Controller | Runs navigation, sensing and the collection cycle |
| Collector | Flap guides litter into the cage, which holds it and drains water |
| Base station | Receives litter for manual sorting and coordinates robots (planned) |

## Swarm level

```mermaid
flowchart TB
  BASE[Base station]
  BASE <--> R1[Robot 1: sector A]
  BASE <--> R2[Robot 2: sector B]
  BASE <--> R3[Robot 3: sector C]
  BASE <--> R4[Robot 4: sector D]
  R2 -. fault: sector B handed over .-> R1
```

The water is divided into equal sectors, one per robot. When a robot fails, a neighbour takes over its sector. This behaviour is demonstrated in the simulation and has not been tested on real robots.

## Open decisions

- Radio link between robots and base, and its range on water
- Positioning method (GPS, beacons or other)
- Where AI recognition runs: on the robot or at the base
