# Gidel Proc10S (Proc10SF Rev2, "Proc10S280"): board feasibility notes (2026-12-19)

Status: future project. Nothing here has been tested on hardware. See [README.md](README.md).

## What the board is
- Proc10S is Gidel's **Stratix 10** card, not Arria 10. Gidel's Arria 10 card is the Proc10A.
- "280" matches Gidel's ordering codes P10S280S0-C / S3-C / S4-B = Stratix 10 **GX 2800, speed grade -2**.
  SX 2800 (with ARM HPS) exists too, "contact Gidel". Read the chip marking (1SG280... = GX, 1SX280... = SX) to confirm,
  and note the package code (F43/F50/F55), which decides which Intel pinout file applies.
- P10S280S4-B: 4 GB on-board DDR4, PHS connector + 2x QSFP28 + 2x SFP28. Other builds: 4x QSFP28 (RGMII replaces PHS).
- The 3 memory interfaces (Gidel datasheet block diagram): Bank A on-board DDR4 (4 GB, diagram says up to 8 GB);
  Banks B and C, each a 72-bit DDR4 (U/R)DIMM 288-pin socket, up to 128 GB each.
- PCIe Gen3 x16 (or standalone). Up to 245 W: 65 W from slot, 180 W from an external connector.
- Clocking: "dual ultra-low-jitter attenuators" plus programmable PLL. Chips not named publicly.
- Config flash, serial flash, uSD, JTAG connector, UART (SoC build only).
- No "Proc10SF" or "Rev 2" naming appears in any public Gidel document found.

## Public pin data: none for this board
- No schematic, user manual, QSF/TCL, BSP or ProcWizard output for Proc10S found on GitHub (code + repo search for
  Proc10S, P10S280, gidel+1SG280/1SX280, ProcWizard) or the web. Only datasheets and marketing pages.
- Gidel-shell projects that do exist on GitHub are for other boards:
  - COMPAS-Lab/sparsity-nx10-matmul-gidel-proj: Proc10N, Stratix 10 NX 1SN21BHU2F53E2VG, 913 pin assignments.
    Different die and package, so ball numbers don't transfer. Useful for Gidel's net naming on Stratix 10 cards:
    qsfp_{tx,rx}_{a..d}, qsfp_ModSelL/LPMode/ResetL/ModPrsL/IntL/scl/sda per cage, pcie_tx/rx x16, pcie_perst,
    phs_tx/rx/io, sd_*, ext_io, g_reservedi (likely board-ID straps, as on the HawkEye), act_led_*, temp_top, carrier_PG.
    It has no DDR4 nets (NX card uses HBM).
  - RCL-lab/NU_MASSIF and UFCCMT/behavioural_emulation: ProceV (Stratix V) Gidel projects. Not relevant here.
- So unlike the HawkEye-20G (3 repos targeting the exact board), the Proc10S map has to come from the hardware.

## How far the device itself gets you (before probing)
- PCIe x16 Gen3: Stratix 10 PCIe hard IP sits in a fixed H-tile, so the 16 lanes are fixed by the device pinout.
  Refclk and PERST are a short candidate list. Expect PCIe to be the easiest interface. (Inference, not tested.)
- DDR4 banks: each must sit in EMIF-capable I/O banks following Intel's byte-lane rules, which shrinks the search.
  Boundary scan (JTAG BST, Intel's free BSDL file) can toggle FPGA pins while a meter or logic probe watches the
  DIMM socket contacts and QSFP/SFP low-speed pins. Non-destructive; no pads under soldered parts needed except Bank A.
  Bank A (soldered DDR4) is the hard one: BST toggling with probing at DDR4 package balls isn't possible; rely on
  EMIF rules + trial designs, or the vias/test points if any.
- QSFP28/SFP28 high-speed lanes: not in boundary scan. Map with loopback modules and a sweep design, like the
  AEW2015 clock-input sweep for the HawkEye. Needs the jitter-attenuator chips programmed first (find their I2C pins
  by BST; read chip markings). This is the biggest unknown.

## Tooling
- Quartus Prime Pro is the only Intel tool for Stratix 10 (and Arria 10). Altera's licensing guide (26.1) lists
  no-cost Pro licenses only for Agilex 3 and Agilex 5 E-series, so building for this card needs a paid Pro licence.
  Quartus Programmer (standalone) is free for loading .sof/flash.
- openFPGALoader (commit e408369, 2026-12-17): support table lists Stratix V and Cyclone parts; Arria 10 IDCODEs are
  in part.hpp (detection) but not listed as supported; no Stratix 10 entries.
- Yosys: synth_intel_alm only targets Cyclone V (checked techlibs, commit f91aaca, 2026-12-18). Mistral is Cyclone V.
- No public Arria 10 or Stratix 10 bitstream documentation project found (GitHub repo search: 0 results).
- Stratix 10 configuration goes through the Secure Device Manager: the configuration file carries Intel-signed SDM
  firmware ahead of the fabric data, and the fabric adds HyperFlex registers. An open flow would at least have to reuse
  the SDM firmware blob from a Quartus-built file. Much larger than the Stratix V effort.
- SX variant only: Linux on the HPS can load fabric images (stratix10-soc FPGA manager). Still needs a built image.

## Public Stratix 10 / Arria 10 reference projects (GitHub code search, default branches, a floor not a census)
- QSF with FAMILY "Stratix 10": 173 files in 26 repos. DEVICE 1SG280*: 11 repos. DEVICE 1SX280*: 15 repos.
  Mostly Terasic DE10-Pro (CTSRD-CHERI, POETSII, debugordie/kyokko, martinkiefer/Scotch), CESNET/ndk-fpga,
  plus OFS/ofs-d5005 (Intel PAC D5005: Stratix 10 SX 2800, 2x QSFP28, DDR4 banks).
- QSF with FAMILY "Arria 10": 369 files in 36 repos (incl. Catapult v3 RE by tow3rs, HawkEye sources).
- These help with IP setup (H-tile PCIe x16, 4x25G Ethernet, DDR4 EMIF on 1SG280/1SX280), not with Gidel's pinout.

## Sources
- Gidel product page: https://gidel.com/product/proc10s-high-performance-scalable-compute-accelerators (vendor)
- Gidel datasheet via distributor: https://www.zerif.co.uk/uploads/Datasheets/gidel_ds_Proc10S_Data_Sheet.pdf (vendor)
- Intel partner listing: https://www.intel.com/content/www/us/en/partner/showcase/offering/a5b3b000000TetkAAC/proc10sintel-stratix-10-based-scalable-highperformance-accelerator-platform.html
- Altera licensing guide, no-cost licences: https://docs.altera.com/r/docs/683472/26.1/altera-fpga-software-installation-and-licensing/acquiring-free-no-cost-licenses
- COMPAS-Lab Proc10N project: https://github.com/COMPAS-Lab/sparsity-nx10-matmul-gidel-proj 
- openFPGALoader: https://github.com/trabucayre/openFPGALoader ; Yosys: https://github.com/YosysHQ/yosys
- Not readable from here: dsp-tdi.com/Gidel/Proc10S_preliminary.pdf (blocked by proxy) - may have more detail.
