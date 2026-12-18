# Gidel HawkEye-20G pin map

`pins.csv` lists 305 FPGA pin assignments for the Gidel HawkEye-20G (Arria 10 GX, F29 package).
Gidel has not published a schematic or project files, so this table is built from three public
projects that agree with each other. See the
[wiki page](https://github.com/connorwk/Recycled-FPGAs/wiki/Gidel-HawkEye-20G-Models) for what is
still unknown.

## Columns

- `feature`: board feature the net belongs to.
- `net`: net name. These are the names Gidel's ProcWizard shell uses (for example `g_reservedi`, `J13_rs422_in`).
- `pin`, `pin_n`: package pin, and the negative pin for differential pairs.
- `bank`, `io_standard`: I/O bank and the standard used where a source gives one.
- `status`:
  - `tested`: used in a design that someone ran successfully on real hardware.
  - `two-sources`: two independent projects give the same pin, but no test exercised it.
  - `shell-only`: only one source, taken from Gidel's shell names. Not exercised. Treat as likely but unproven.
- `sources`: which projects give the pin (with their own net name in brackets when it differs).
- `notes`: anything extra, such as what drives a clock.

## Sources

| Source | Board | What it covers |
| --- | --- | --- |
| [AEW2015/Arria10-HawkEye-20G-48](https://github.com/AEW2015/Arria10-HawkEye-20G-48) (commit 49d3709) | HawkEye-20G-480, PCB rev 5B23, 10AX048E4F29E3SG | Full board net list "transcribed from the legacy board shell", plus designs tested on hardware in Dec 2026: Si5338 programming, both SFP+ cages at 10G, both DDR4 banks full-span, PCIe Gen3 x8 |
| [pavelfpl/gidel_hawkeye_pcie_design](https://github.com/pavelfpl/gidel_hawkeye_pcie_design) (commit a645056) | HawkEye 20G-48 | Working PCIe design: lanes, refclk, PERST, 125 MHz clock, 5 LEDs. Pins found by experiment |
| [debugordie/kyokko](https://github.com/debugordie/kyokko), `boards/hawkeye` (commit c925702) | HawkEye-40G-48 (4x SFP+) | 125 MHz clock, PERST, SFP refclk and four SFP+ lanes. Its middle two lanes are the 20G's two cages |

## Thanks

This table exists because these people published their work on the HawkEye:

- [AEW2015](https://github.com/AEW2015), for the full HawkEye-20G-480 net list and the hardware-tested reference designs that confirm most of it.
- [pavelfpl](https://github.com/pavelfpl), for the working PCIe design and for finding the PCIe and LED pins by experiment.
- Yasunori Osana ([debugordie](https://github.com/debugordie), University of the Ryukyus), for the Kyokko HawkEye-40G constraints that confirm the clocks, reset and SFP+ lanes.
- [COMPAS-Lab](https://github.com/COMPAS-Lab), whose published Gidel ProcWizard project for a different board (Proc10N) confirmed that the net names here are Gidel's own.

The 10AX016 (-16) variant uses the same package, so these pins very likely carry over, but no source tested a -16 board.
