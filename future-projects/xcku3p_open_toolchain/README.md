# Open-source toolchain for the XCKU3P (Alibaba AS02MC04): future project

**Status: possible future project. Research only, nothing tested on hardware yet (notes from 2026-12-19).**

Goal: reverse engineer the Kintex UltraScale+ XCKU3P bitstream and add place-and-route support for it to
open-source toolchains, using our own designs built with Vivado (free for this part). Board details and pins:
[pinouts/alibaba_as02mc04](../../pinouts/alibaba_as02mc04/README.md).

**Verdict: feasible.** A public (CC0) bitstream database for the exact XCKU3P die appeared in September 2026,
so this is mostly integration and gap-filling, not reverse engineering from scratch. Confidence: high on the
tooling status (read from the repositories on 2026-12-19), medium on the effort estimates (judgment only).

## Clean-room approach

- Study bitstreams of our own designs built through Vivado. Don't read Vivado's code.
- Querying Vivado's device model through its Tcl API (tiles, wires, pips, site types), as Project X-Ray and
  Project U-Ray do, fits this rule (decided 2026-12-19). So the U-Ray database and flow can be used.
- Prefer that Tcl route over RapidWright's device files, which AMD ships (closer to mining shipped device data).

## Open tooling today

| Piece | Status for XCKU3P | Maturity |
|---|---|---|
| Vivado | Free: WebPACK in 2025.2, free node-locked BASIC licence in 2026.1 (checked per part by the U-Ray README, 2026-09-29) | Vendor |
| JTAG programming | [openFPGALoader](https://github.com/trabucayre/openFPGALoader) (commit e408369): xcku3p "Memory: OK, Flash: OK", board `alibaba_u3p`, prebuilt `spiOverJtag_xcku3p-ffvb676` for flash. One report of a wrong IDCODE with a Digilent HS2 | Works |
| Synthesis | [Yosys](https://github.com/YosysHQ/yosys) `synth_xilinx -family xcup` (commit f91aaca): LUTs, carry, BRAM, URAM, DSP48E2 | Good |
| Bitstream database | [mithro/prjuray-db-ultrascaleplus](https://github.com/mithro/prjuray-db-ultrascaleplus) (snapshot 2026-09-28, CC0) has an **xcku3p die** (shared with xcku5p): tile grid and per-tile-type bits. Checked on 20 held-out designs: median 94 undocumented set bits per design, 0 unowned bits. Has CLB (LUT INIT, CARRY8, FFs), INT routing, BRAM, URAM, HPIO/HDIO, CMT, XIPHY, GTY, PCIe4 and BITSTREAM.* register options. **No DSP bits yet.** No mux groups, tile connectivity or package pins. No independent review yet | Early but real |
| Database generator | [mithro/prjuray](https://github.com/mithro/prjuray) `generic/` (commit bafc298, Apache-2.0): random designs, Vivado reports which features each uses, bits correlated; also extracts timing from Vivado speed models. Upstream [f4pga/prjuray](https://github.com/f4pga/prjuray) last changed 2022 | Active (Sept 2026) |
| Bitstream assembly | prjuray `utils/fasm2frames.py`, `fasm2bit.py`, `bit2fasm.py`, `tools/assemble.cpp` (adds frame ECC). Packet format in AMD UG570. Not yet checked against the new database | Partly there |
| Place and route | [gatecat/nextpnr-xilinx](https://github.com/gatecat/nextpnr-xilinx) (commit 8f178fc, 2024-10): UltraScale+ arch with LUT/FF/carry/BRAM/IO, SERDES, IDELAY, BUFG*, MMCM/PLL, URAM, DSP48E2 (no cascade). Chip database from RapidWright; bitstream written by RapidWright + Vivado; no FASM output for UltraScale+. Upstream [nextpnr](https://github.com/YosysHQ/nextpnr) lists only Xilinx 7-series | Experimental, unmaintained |

Today's best open flow: Yosys → nextpnr-xilinx → RapidWright → **Vivado writes the bitstream** →
openFPGALoader. No public Vivado-free UltraScale+ bitstream was found.

## Plan (one person, part time; rough estimates)

| Phase | Work | Size | Confidence |
|---|---|---|---|
| 0 | Back up the flash; Vivado blinky on the LEDs; scripted reference builds | days | high |
| 1 | **Round trip:** decode our own Vivado blinky with the xcku3p database to FASM, re-assemble with fasm2bit, load with openFPGALoader, see it blink. Proves database, assembler and ECC/CRC. Then run U-Ray `generic/` locally to reproduce and extend the database | 1-3 weeks | high |
| 2 | Fill what a bitstream writer needs: mux groups, tile connectivity, package pins; check the database on our own designs | weeks | medium-high |
| 3 | P&R: nextpnr chip database from the Vivado Tcl dump instead of RapidWright, plus a UltraScale+ FASM backend using U-Ray feature names. Goal: LUT/FF/carry/BRAM/IO/BUFG blinky with no Vivado in the build | 1-3 months | medium |
| 4 | MMCM/PLL, URAM, DSP (decode first), then GTY and PCIe4 hard blocks for SFP28 and PCIe, probably starting from Vivado's hard-block attribute bits as templates | months each for GTY/PCIe | medium-low |
| 5 | Timing-driven P&R from the extracted speed models | later | medium |

## Risks

- The database is one person's unreviewed snapshot; DSP is a hole and rare bits remain.
- GTY and PCIe4 hard blocks have thousands of attributes; fully open SFP28/PCIe is the long pole.
  Fabric-only designs (LEDs, GPIO, on-chip memory) are near term.
- nextpnr-xilinx's UltraScale+ code is from 2024 and built around RapidWright, and isn't upstream.
- Board quirks: no flash fallback, PCIe x4 training, POST trouble with some images (see the board README).
- No signed-firmware or eFuse obstacle seen: the factory image is plain, unlike Stratix 10's SDM.

## Figured out

- XCKU3P is free in Vivado; open JTAG/flash programming works; Yosys synthesizes for it.
- A CC0 bitstream database and the generator that built it exist for this exact die.
- An experimental UltraScale+ P&R arch exists in nextpnr-xilinx.

## Not figured out

- DSP configuration bits; parts of GTY/PCIe4; mux groups, tile connectivity, package pins.
- Whether prjuray's assembler produces bitstreams the XCKU3P accepts (phase 1 answers this).
- How much of nextpnr-xilinx's UltraScale+ code survives a move off RapidWright.

## Sources

- U-Ray database: https://github.com/mithro/prjuray-db-ultrascaleplus (commit 9e7d3e7)
- U-Ray generic flow: https://github.com/mithro/prjuray (commit bafc298, 2026-09-30)
- Upstream U-Ray: https://github.com/f4pga/prjuray (commit c550b03, 2022)
- nextpnr-xilinx: https://github.com/gatecat/nextpnr-xilinx (commit 8f178fc, 2024-10-11)
- nextpnr: https://github.com/YosysHQ/nextpnr (commit 0989c9d)
- openFPGALoader: https://github.com/trabucayre/openFPGALoader (commit e408369)
- Yosys: https://github.com/YosysHQ/yosys (commit f91aaca)
- AMD UG570, UltraScale Architecture Configuration: https://www.amd.com/content/dam/xilinx/support/documents/user_guides/ug570-ultrascale-configuration.pdf

## Thanks

- Tim Ansell ([mithro](https://github.com/mithro)), for the generic U-Ray flow and the XCKU3P bitstream database.
- The F4PGA / Project U-Ray and Project X-Ray contributors, for the methods and tools this builds on.
- [gatecat](https://github.com/gatecat), for nextpnr-xilinx and its UltraScale+ support.
- Gwenhael Goavec-Merou ([trabucayre](https://github.com/trabucayre)), for openFPGALoader.
- The Yosys and RapidWright teams.
