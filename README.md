# 4-to-1 filament hub with sensor and purge station for MMX

Two 3D-printed assemblies for running the [Multi Material Extruder (MMX)](https://www.printables.com/model/1181017-mmx-multi-material-extruder-exclusive-final-releas) on an Ender 3 Pro with Klipper:

- **4-to-1 hub:** merges four filaments into one step-free channel right above the extruder, and detects them with a ball and a microswitch.
- **Purge station:** a servo swings a tray under the nozzle, catches the purge, wipes the nozzle on a silicone lip and drops the blob into a bin.

> [!WARNING]
> **Untested prototype.** It has been checked on the model and in simulation, but not yet on a real machine. The arm moves by itself next to the hot nozzle: run the first tests cold, keep the emergency stop within reach, and have someone experienced check the build.

![Overview of both assemblies on the printer](docs/img/sheet-1.png)

All four technical sheets are in [`docs/drawings.pdf`](docs/drawings.pdf): overview, [how it works](docs/img/sheet-2.png), [parts and printing](docs/img/sheet-3.png), and [assembly and setup](docs/img/sheet-4.png).

## What's in the repo

| Folder | Contents |
|---|---|
| [`3mf/`](3mf) | All nine parts laid out on a 220 × 220 mm bed, with their walls, infill and layer height |
| [`stl/`](stl) | Each part on its own, oriented for printing |
| [`step/`](step) | Each part and the full assembly, for editing in any CAD program |
| [`klipper/`](klipper) | `purge_mmx.cfg`, with the macros and the Happy Hare settings |
| [`docs/`](docs) | The sheets as PDF and images, and the [assembly guide](docs/assembly.md) |
| [`src/`](src) | The original parametric design, in Partdown (plain text) |

## Compatibility

It was designed for the setup below. For anything else you will need to adapt the model.

- Ender 3 Pro with Klipper, a [belt-driven Z axis](https://github.com/kevinakasam/BeltDrivenEnder3) and this [direct drive bracket](https://www.printables.com/model/670279-ender-3-v2-direct-drive-bracket-for-dual-gear-extr).
- Metal dual-gear extruder with a lever. Measure the lever before printing the adapter: 24.0 mm from side to side, 9.0 mm thick, with a 3 mm hole and a 5 mm mouth.
- The adapter's two hub screws are 20.0 mm apart.

## Printing

PETG, 0.4 mm nozzle, about 103 g in total. No part needs supports. **Turn them off in the slicer**, because you could not remove them from inside the hub's channels.

| No. | Part | Walls | Infill | Layer |
|---|---|---|---|---|
| 1 | 4-to-1 hub (5 mm brim) | 4 | 40% | 0.16 |
| 2 | Sensor cover | 3 | 30% | 0.20 |
| 3 | Extruder adapter | 6 | 100% | 0.16 |
| 4 | Guide bushing (5 mm brim) | 4 | 100% | 0.12 |
| 5 | X beam anchor | 4 | 50% | 0.20 |
| 6 | Servo bracket | 4 | 35% | 0.20 |
| 7 | Swing arm | 4 | 60% | 0.20 |
| 8 | Purge tray | 3 | 40% | 0.16 |
| 9 | Purge bin | 3 | 15% | 0.20 |

Start with the adapter and the bushing, and check that they fit your lever.

## Bill of materials

- 1 Omron D2F or Kailh GM 4.0 microswitch, no lever
- 1 steel ball, 4 mm
- 4 PC4-M6 pass-through fittings, and 4 mm PTFE tube
- 1 MG90S 180° servo with its horns and screws
- 6 M3 heat-set inserts (Ø4.5 × 3 mm)
- 4 M3 × 10 and 2 M3 × 8 button-head screws
- 2 M3 × 6 and 1 M4 × 10 countersunk screws
- 2 M2 × 10 screws with nuts
- 1 M4 T-nut for 2020 extrusion
- 2 mm silicone sheet: one 16 × 20 mm piece and one 20 × 12.8 mm piece
- 1 step-down converter, 24 V to 5 V (2 A or more), and 1 capacitor, 470 µF (10 V or more)
- High-temperature RTV silicone and 26 AWG wire

## Assembly

Follow the [assembly guide](docs/assembly.md). The step that matters most is setting the sensor's click point:

1. With the hub off the printer, push a 1.6 mm drill bit 25 mm in from below, smooth end first.
2. Move the microswitch in until it clicks, then tighten the two M2 screws.
3. Pull the bit out. The switch must release.
4. Run filament through each inlet ten times. It must be detected every time and slide without effort.

## Klipper

1. Copy [`klipper/purge_mmx.cfg`](klipper/purge_mmx.cfg) to your config folder and add `[include purge_mmx.cfg]` to `printer.cfg`.
2. Change everything marked `SET`: the servo pin, the parked and deployed angles, and the purge X. `initial_angle` must match the parked angle.
3. Run `PURGE_COLD_TEST` for one full cycle without extruding.

| Macro | What it does |
|---|---|
| `PURGE_MMX` | Purges and wipes. Uses the volume Happy Hare calculates, or `VOLUME=` in mm³ |
| `PURGE_WIPE_NOZZLE` | Only wipes the nozzle on the lip |
| `PURGE_PARK` | Moves the arm over the bin |
| `PURGE_COLD_TEST` | Full cycle without extruding |
| `PURGE_BIN_EMPTIED` | Resets the bin counter |

> [!CAUTION]
> Call `PURGE_PARK` before every `G28` and before anything that lowers Z. With the arm deployed, lowering Z drives it into the bed.

The settings for [Happy Hare](https://github.com/moggieuk/Happy-Hare) are at the end of the file. The hub's sensor sits before the drive gears, so it is the extruder sensor (`extruder_switch_pin`), not the toolhead one.

## Known limitations

- The station assumes the nozzle can at least reach the right edge of the bed. Check it by hand with the motors off.
- With Z at 0, the parked arm clears the screen by about 2.3 mm, according to the model.
- Carriage clearances were checked with the stock hotend, not with wider printed ducts.
- In simulation, the adapter withstands a 10 N pull on the tubes with a safety factor of 3.1. That leaves out heat and repeated pulls.
- The sensor was calculated for PLA. It may not detect TPU.
- 60 blobs per bin is an estimate.

## Licence

Copyright © 2026 pagarca.

- **Design and documentation** (everything except `klipper/`): [CERN-OHL-S-2.0](LICENSE), strongly reciprocal. You may use, modify, make and sell it. If you distribute a modified version, or parts made from one, you must share your sources under the same licence.
- **Macros** (`klipper/`): [GPL-3.0-or-later](klipper/LICENSE).

> This source describes Open Hardware and is licensed under the CERN-OHL-S v2. You may redistribute and modify this source and make products using it under the terms of the CERN-OHL-S v2 (https://ohwr.org/cern_ohl_s_v2.txt). This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.
>
> Source location: https://github.com/pagarca/ender3-mmx-hub

## Credits

This is an independent project with no official link to any of the following. It includes none of their files.

- [MMX, Multi Material Extruder](https://www.printables.com/model/1181017-mmx-multi-material-extruder-exclusive-final-releas), the multi-material system it was made for.
- [UBBI Toolhead Filament and Sensor Hub](https://www.printables.com/model/1113510-ubbi-toolhead-filament-and-sensor-hub), a reference for the idea of a toolhead hub with a sensor.
- [BeltDrivenEnder3](https://github.com/kevinakasam/BeltDrivenEnder3), whose CAD was used to measure the printer.
- [Happy Hare](https://github.com/moggieuk/Happy-Hare), the multi-material software the macros integrate with.
