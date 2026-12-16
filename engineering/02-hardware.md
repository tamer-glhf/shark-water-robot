# 2. Hardware

"Visible" means the part can be seen in the prototype photos. "To document" means it still needs a model number, photo or measurement from the builder.

| Part | Function | Evidence |
| --- | --- | --- |
| Two pontoons | Buoyancy and a stable, wide stance | Visible |
| Cross-beam | Joins the pontoons above the cage mouth | Visible |
| Deck | Carries the servo and flap mechanism | Visible |
| Top shell with screw tabs | Covers the electronics, removable | Visible |
| Ultrasonic sensing | Two round transducers on the front face | Visible, model to document |
| Servo | Drives the flap mechanism | Visible, model to document |
| Linkage arm and shaft | Carry motion to the flap | Visible |
| Flap | Guides litter into the cage | Visible, function to confirm in tests |
| Collection cage | Holds litter, lets water drain | Visible |
| Controller | Runs the software | To document |
| Motors and propellers | Movement | To document |
| Battery | Power | To document |
| Camera | Litter recognition | Planned |
| Water-quality sensors | Monitoring | Planned |

## Measurements to record

| Quantity | Value | How to measure |
| --- | --- | --- |
| Length × width × height, mm | | Ruler or calipers |
| Mass with battery, g | | Kitchen scale |
| Draft when floating, mm | | Mark the waterline on a pontoon |
| Cage inner volume, L | | Length × width × height |
| Maximum cage load before the deck gets wet, g | | Add known weights in still water |
| Battery voltage and capacity | | Battery label |

## Buoyancy check

The robot floats while its total mass stays below the mass of water the pontoons can displace:

```text
m_max = ρ · V_pontoons
```

`ρ` is water density (about 1000 kg/m³ for fresh water) and `V_pontoons` is the sealed volume of both pontoons. Keep a clear reserve for the litter load and waves.

## Known build risks

- The shell joint is sealed with hot glue. Check it for leaks before every water test.
- The sensor openings and the opening in the top shell are possible water entry points.
- Keep the electronics and battery above the waterline, and disconnect the battery before opening the shell.
