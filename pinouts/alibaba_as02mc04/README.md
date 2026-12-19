# Alibaba Cloud AS02MC04 (Kintex UltraScale+ XCKU3P)

**Status: fully usable with Vivado. The community has mapped the board and run PCIe, both SFP28 cages at
10G/25G, clocks, LEDs and I2C on real hardware. Notes from 2026-12-19; not yet tested on our own board.**

The AS02MC04 is a retired Alibaba Cloud SmartNIC, sold cheaply second hand. Alibaba has published no
schematic or manual. `pins.csv` lists 78 FPGA signals (55 rows, differential pairs on one row), taken from
the [AS02MC04-BSP](https://github.com/yeoshuyi/AS02MC04-BSP) pin table, which cross-checks six community
sources and backs its claims with hardware logs.

For open-source toolchain support of the XCKU3P (bitstream database, place and route, a plan), see
[future-projects/xcku3p_open_toolchain](../../future-projects/xcku3p_open_toolchain/README.md).

## The board

| | |
|---|---|
| FPGA | XCKU3P-FFVB676, IDCODE `0x04A63093`. Speed grade: DNA lookups report **-1E**; build for `xcku3p-ffvb676-1-e` (one community board file says -2). VCCINT 0.85 V, so not a -L part |
| Resources | 162k LUTs, 360 BRAM36 (1.6 MiB), 48 URAM (1.7 MiB), 1368 DSP, 16 GTY |
| Host | PCIe Gen3 x8 edge on GTY quads 224/225, lane 0 = GTYE4 X0Y7 (lane order reversed relative to the Vivado default). PCIe refclk from the slot only |
| Network | 2x SFP28 on GTY quad 227 (X0Y15, X0Y14), 156.25 MHz refclk. No TX_DISABLE pin |
| Clocks | 100 MHz LVDS oscillator (Y2, HP bank 67), 156.25 MHz SFP oscillator (Y1) |
| Memory | **No external DRAM** |
| Config | 32 MiB Micron MT25QU256 QSPI (1.8 V), master SPI x4; standard JTAG header |
| Other | 9 LEDs, reset button SW1, 24C64 EEPROMs on a local I2C bus and on the PCIe SMBus (with a PCA9535 expander), DS28E15 1-Wire authenticator, 6-signal header J5 |
| I/O voltage | HD banks 86/87 measured at 3.28 V, so LVCMOS33 (not LVCMOS18 as one board file says). HP bank 67 is 1.8 V |
| Names | openFPGALoader board `alibaba_u3p`; LiteX platform `alibaba_xcku3p`. One card was labelled `R1291-F9003-02`. No board revisions reported |

## Before you power it up

- **Back up the QSPI flash first.** The factory image can't be downloaded anywhere, and the flash has no
  fallback image (two images at 0x50 and 0x1001050, WBSTAR = 0, no IPROG). Read it more than once and compare.
- **Some PCs fail POST with the factory image fitted.** Writing a simple image (for example the BSP's blinky)
  is reported to fix it.
- **PCIe trains at x4 in most hosts,** even in x8/x16 slots; x8 was logged once, at Gen1, on an Intel DH67BL.
  The cause is unknown. Gen3 x4 gives about 3.9 GB/s.
- A PCIe image loads from flash in about 180 ms, beyond the 100 ms PCIe budget.
- The factory image is unencrypted (parsed packet by packet by Chester Gillon).

## Figured out

- Every pin in `pins.csv` marked `agreed`: clocks, PCIe lanes, refclk and PERST#, both SFP28 lanes with
  their status pins and I2C, LEDs, button, both I2C/SMBus buses.
- On hardware (per the sources below): clock frequencies measured, GTY IBERT error-free at 10.3125 and 25 Gb/s
  on both cages, 10G and 25G Ethernet, PCIe DMA (Gen3 x4), SYSMON, flash backup and programming.
- Programming: Vivado hw_server, or openFPGALoader (`-b alibaba_u3p`; xcku3p memory and flash supported).
- Vivado: the XCKU3P is in the free edition (WebPACK in 2025.2, free BASIC licence in 2026.1).

## Not figured out

- `unverified` pins: the J5 header GPIOs (A14, E12, E13, F10, C9, D9) and the 1-Wire line (A15). They appear
  only in commented-out constraints. A15 sits in 1.8 V bank 67, so it can't be LVCMOS33.
- Why PCIe trains at x4.
- Which speed grade each board really has (read your own DNA).
- One report of openFPGALoader reading a wrong IDCODE with a Digilent HS2 cable; unexplained.
- No schematic: power rails, the EEPROM contents and the 1-Wire authenticator's use are not documented.

## Columns in pins.csv

- `feature`, `net`: board feature and net name (BSP naming).
- `pin`, `pin_n`: package pin, and the negative pin for differential pairs.
- `bank`, `io_standard`, `dir`: I/O bank (type), I/O standard, direction.
- `status`: `agreed` = the same pin in at least three independent sources; `unverified` = only in commented-out constraints.
- `sources`: source keys, explained below.
- `notes`: board designator (ref), package pin function, and remarks.

## Sources

| Key / source | Who | What it gives | Trust |
| --- | --- | --- | --- |
| [yeoshuyi/AS02MC04-BSP](https://github.com/yeoshuyi/AS02MC04-BSP) (commit 9f0646e, MIT) | yeoshuyi | The pin table this file is built from; board quirks; hardware logs for clocks, IBERT, Ethernet, PCIe DMA, SYSMON; flash backup scripts | Highest |
| `taxi`: [fpganinja/taxi](https://github.com/fpganinja/taxi) `src/cndm/board/AS02MC04` (commit cc70b27) | Alex Forencich | Complete NIC design, board designators, I2C device map | High |
| `tifer`: [TiferKing/as02mc04_hack](https://github.com/TiferKing/as02mc04_hack) (MIT) | Tifer King | The original reverse engineering: Vivado board files, IBERT example | Medium (I/O standard and speed grade wrong) |
| `chester`: [Notes about Alibaba Cloud AS02MC04 NIC Card](https://gist.github.com/Chester-Gillon/765d6286b1c34c7dc26a7b4c4dd0c48c) | Chester Gillon | DNA/speed grade, flash part, factory bitstream parse, PCIe lane-reversal and enumeration tests | High |
| `quake0day`: [alibaba-as02mc04-corundum](https://github.com/quake0day/alibaba-as02mc04-corundum) | Si Chen | Corundum NIC port, 2x10G verified port to port | High for SFP |
| `jyohukuchan`: [Alibaba-XCKU3P-FPGA-25G-and-RDMA](https://github.com/jyohukuchan/Alibaba-XCKU3P-FPGA-25G-and-RDMA) (BSD-2) | jyohukuchan | Native 25GbE against a ConnectX-4 | High for SFP |
| `oneb1ank`: [pcileech-as02-3p](https://github.com/OneB1ank/pcileech-as02-3p) | HChai | PCILeech port; constraints derived from Taxi | Cross-check |
| `cupiad`: [Cupiad/Alibaba-AS02MC04](https://github.com/Cupiad/Alibaba-AS02MC04) | Cupiad | JTAG notes; constraints all commented out | Cross-check |
| [dkozel/Alibaba-Cloud-FPGA](https://github.com/dkozel/Alibaba-Cloud-FPGA), [litex-boards](https://github.com/litex-hub/litex-boards) `alibaba_xcku3p.py` | Derek Kozel | Notes collection, LiteX platform | Medium |
| [bit-otter-jp/AS02MC04-XCKU3P](https://github.com/bit-otter-jp/AS02MC04-XCKU3P) | bit-otter-jp | Careful bring-up and PCIe/XDMA records | Medium-high |
| [controlpaths.com article](https://www.controlpaths.com/2026/01/18/as02mc04-kintex-ultrascale-plus/), [fox_charon on cnblogs](https://www.cnblogs.com/foxcharon/p/23519658) | P. Trujillo, fox_charon | SFP GT placement; factory flash layout (cited via the BSP, not read directly) | - |

Accessories: [Miqeo/sfp_pmod_alibaba](https://github.com/Miqeo/sfp_pmod_alibaba) (an SFP-slot module that
brings out general-purpose I/O) and [BushyToaster88/as02mc04-jtag-adapter](https://github.com/BushyToaster88/as02mc04-jtag-adapter)
(a JTAG adapter PCB for a Digilent HS3).

## Licence

`pins.csv` is derived from `board/pinout.csv` of yeoshuyi/AS02MC04-BSP, Copyright (c) 2026 Yeo Shu Yi,
under the MIT licence; the full notice is in [LICENSE-pins.txt](LICENSE-pins.txt). The columns were
rearranged and differential pairs merged; no pin was changed.

## Thanks

This board is usable because these people published their work:

- Yeo Shu Yi ([yeoshuyi](https://github.com/yeoshuyi)), for the cross-checked pin table, hardware evidence and BSP.
- Alex Forencich ([alexforencich](https://github.com/alexforencich)), for the Taxi board support and Corundum.
- Tifer King ([TiferKing](https://github.com/TiferKing)), who first reverse engineered the board.
- Chester Gillon ([Chester-Gillon](https://github.com/Chester-Gillon)), for the PCIe and flash investigations.
- Derek Kozel ([dkozel](https://github.com/dkozel)), for the notes collection and the LiteX platform.
- Si Chen ([quake0day](https://github.com/quake0day)), [jyohukuchan](https://github.com/jyohukuchan), HChai ([OneB1ank](https://github.com/OneB1ank)),
  [Cupiad](https://github.com/Cupiad), [bit-otter-jp](https://github.com/bit-otter-jp), [Miqeo](https://github.com/Miqeo),
  [BushyToaster88](https://github.com/BushyToaster88), P. Trujillo and fox_charon, for ports, tests, tools and articles.
- Gwenhael Goavec-Merou ([trabucayre](https://github.com/trabucayre)), for openFPGALoader support of this card.
