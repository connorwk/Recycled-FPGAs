# Gidel Proc10S (Stratix 10 SX 2800): future project

**Status: possible future project. Research only, nothing tested on hardware yet (notes from 2026-12-19).**

The board is a Gidel Proc10SF Rev2 labelled "Proc10S280_SoC": a Gidel Proc10S accelerator card with an Intel/Altera
Stratix 10 SX 2800 (1SX280, quad Cortex-A53 HPS). It has PCIe Gen3 x16, QSFP28/SFP28 cages and three DDR4 interfaces
(one soldered bank, two 72-bit DIMM sockets).

## Notes in this folder

- [board-feasibility.md](board-feasibility.md): what Gidel's public documents say about the board, why no public pin
  map exists, how PCIe, the memory banks and the QSFP28s could be mapped without destructive work, and public
  Stratix 10 / Arria 10 reference projects.
- [stratix10-1sx280-open-tooling.md](stratix10-1sx280-open-tooling.md): which Quartus routes can build designs for the
  1SX280 (only a 30-day evaluation is free), what can be done with free tools alone, and a clean-room plan for
  documenting Stratix 10 JTAG configuration, the SDM image container, HPS boot and the fabric bitstream for open tooling.

## Figured out

- Proc10S is Gidel's Stratix 10 card (their Arria 10 card is the Proc10A). Ordering codes P10S280S* use the 2800 device.
- Memory layout from Gidel's datasheet: Bank A on-board DDR4, Banks B and C one 72-bit DDR4 DIMM socket each.
- Quartus Pro still supports 1SX280H/L (25.3 release notes). No permanent free licence covers Stratix 10;
  the free standalone Programmer and Tools can program and read fuses; Stratix 10 supports SVF for JTAG configuration.
- Altera publishes prebuilt 1SX280HU2F50 images for its SX SoC dev kit, a free corpus for studying the image container.

## Not figured out

- Any board pin assignment. No schematic, QSF or Gidel project for the Proc10S is public.
- Exact FPGA package and tile type on this board (read the chip marking: 1SX280H/L, F43/F50/F55).
- Whether an owner key has been burned into the security eFuses (would block unsigned images). Check with a fuse read first.
- Which clock chips feed the transceivers and how they're configured.
- Quartus licence terms on studying generated bitstreams; whether the 30-day evaluation is once per machine.

## Feasibility at a glance

| Goal | Feasibility |
| --- | --- |
| Use the board with a paid Quartus Pro licence and own pin mapping | Medium |
| Open JTAG programming for Stratix 10 (openFPGALoader/OpenOCD) | High |
| Open image packaging and HPS boot (reusing Intel's signed SDM firmware) | Medium |
| Full open synthesis, place-and-route and bitstream flow for Stratix 10 | Low, multi-year |

## Thanks

- [COMPAS-Lab](https://github.com/COMPAS-Lab), whose published Gidel ProcWizard project for the Proc10N
  ([sparsity-nx10-matmul-gidel-proj](https://github.com/COMPAS-Lab/sparsity-nx10-matmul-gidel-proj)) shows Gidel's net
  naming on a Stratix 10 card.
- The [openFPGALoader](https://github.com/trabucayre/openFPGALoader), [Yosys](https://github.com/YosysHQ/yosys) and
  [Mistral](https://github.com/Ravenslofty/mistral) projects, whose current device support is summarised in these notes.

All other sources (Gidel and Altera documents) are listed at the end of each note.
