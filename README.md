# SHARK: water-cleaning robot swarm

SHARK is a student engineering project: small autonomous surface robots that collect floating litter and monitor water quality. Each robot sweeps its own sector of a lake or river the way a robot vacuum sweeps a room, and returns to a base station when its cage is full.

**[Open the project website](https://tamer-glhf.github.io/shark-water-robot/)**: live swarm simulation and interactive 3D model.

![Swarm simulation: four robots sweeping four sectors of a polluted bay](engineering/img/swarm-simulation.png)

*Simulation running on the project website. Robots, litter and water readings are modelled, not measured.*

## The prototype

| Front | Top | Open deck | Rear |
| --- | --- | --- | --- |
| ![Front view](docs/img/p-front.jpg) | ![Top shell](docs/img/p-top.jpg) | ![Deck without the shell](docs/img/p-deck.jpg) | ![Rear view](docs/img/p-rear.jpg) |

A 3D-printed catamaran: two pontoons, a deck between them, a removable top shell, a slatted collection cage and a flap driven through a linkage.

## Project status

| Part | Status |
| --- | --- |
| Hull, deck, shell, cage | Built |
| Servo, linkage and flap | Built, no water-test data yet |
| Ultrasonic sensing | Installed on the front face |
| Swarm simulation and website | Working |
| Propulsion, controller, battery | Not documented yet |
| Camera and AI litter recognition | Planned |
| Water-quality sensors | Planned |
| Multi-robot coordination on real hardware | Planned |

No water-test results have been recorded in this repository yet. See the [test plan](engineering/04-test-plan.md).

## Repository structure

```text
shark-water-robot/
├── README.md
├── LICENSE                   Copyright notice
├── docs/                     Project website (served by GitHub Pages)
│   ├── index.html            Swarm simulation, 3D model, project story
│   └── img/                  Prototype photos
└── engineering/
    ├── 01-architecture.md    System modules and data flow
    ├── 02-hardware.md        Parts, what is verified, what is open
    ├── 03-control-logic.md   State machine, sweeping, fault handling
    └── 04-test-plan.md       Six test stages and record sheet
```

## Run the website locally

```bash
git clone https://github.com/tamer-glhf/shark-water-robot.git
cd shark-water-robot
python -m http.server 8000 --directory docs
```

Open <http://localhost:8000>. There is nothing to build or install. An internet connection is only used to load the Archivo font.

## Roadmap

1. Document the electronics: controller, motors, battery, wiring.
2. Complete the single-robot water tests.
3. Add the camera and train litter recognition.
4. Add water-quality sensors and data logging.
5. Run two or more robots together.
6. Later: solar charging, on-board sorting, a live web map and app.

## Credits

Project author: Abzhan Tamerlan, Kazakhstan, 2026.
Sponsor: TRONIX.

## Copyright

© 2026 Abzhan Tamerlan. All rights reserved. This project is public to view, not open source. See [LICENSE](LICENSE).
