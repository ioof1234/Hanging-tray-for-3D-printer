# Under-counter organizer

A decorative wall tray for bottles, tubes and jars. It hangs on the wall under a bathroom counter, so the countertop and mirror stay clear. It prints in one piece with no supports.

![Finished white tray with flower cut-outs and arches along the front](hanging-tray.jpg)

> **Untested design.** The strength figures below come from simulation only. The tray has been printed, but not load-tested yet. Have someone qualified check the design and the wall fixing before you hang it, especially if it will hold glass.

## Files

| File | Use |
|---|---|
| `under-counter-organizer.3mf` | Print file. Includes 5 walls, 40% infill and 0.20 mm layers |
| `under-counter-organizer.stl` | Shape only, with no print settings |

## Size

| | |
|---|---|
| Length | 250 mm |
| Depth from the wall | 132 mm |
| Height at the wall | 60 mm |
| Front height | 30-37 mm |
| Screw holes | 2, one on each side, 5.5 mm |

It needs a print bed of at least 260 x 260 mm and about 270 mm of clear wall. It holds roughly 19 small bottles, tubes and jars.

## Print settings

Designed for a Creality K2 with a 0.4 mm nozzle and plain PETG.

| Setting | Value |
|---|---|
| Material | PETG, about 262 g (86 m of 1.75 mm filament) |
| **Walls** | **5** |
| **Infill** | **40%**, gyroid |
| Layer height | 0.20 mm |
| Top / bottom layers | 5 / 5 |
| Nozzle / bed | 245 C / 75 C, or as your spool says |
| Part cooling fan | Off for 3 layers, then 30-50% |
| Supports | None |
| Brim | 3 mm at most |

Print it flat on its floor. The walls and infill matter for strength. Temperatures and fan speeds are typical PETG starting points, not tested values.

**Do not use** TPU, which is too flexible. PLA slowly sags under constant weight. Creality Hyper ABS fell short of the strength target in simulation.

## Hanging it

1. Scan the wall for pipes and cables before drilling.
2. Fix each screw into a wood stud, or use a metal toggle anchor with a safe working load of at least 45 kg. Do not use plain plastic plugs.
3. Leave enough height above the tray to lift out your tallest bottle.
4. Put tall and heavy bottles at the back. A hard knock could tip them over the low front.

One anchor could see about 38 kg of pull if someone leans on a front corner of a full tray.

## Simulated strength in PETG

The target was 2 times the load. The wall, the anchors and poor layer bonding are not covered.

| Load | Result |
|---|---|
| 100 N lean on a front corner, 4 kg of bottles | 2.25 |
| 100 N lean on a front corner, 6.3 kg of bottles | 2.17 |
| 50 N tug on the front, 4 kg of bottles | 2.23 |
| 80 N knee bump from below, empty | 2.16 |
| 4 kg for 10 years at 30 C | 2.82, sagging about 1.1 mm |

## License

Designed by [ioof1234](https://github.com/ioof1234). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See `LICENSE`.
