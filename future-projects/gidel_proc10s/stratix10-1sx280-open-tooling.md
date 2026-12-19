# Stratix 10 SX 1SX280: free build routes and a clean-room plan for open tooling (2026-12-19)

Status: future project, research only. See [README.md](README.md).

The board in hand reads "Proc10S280_SoC", so it should be a 1SX280 (Stratix 10 SX 2800, quad Cortex-A53 HPS).
Read the full marking: 1SX280H... = H-tile, 1SX280L... = L-tile, and the package code (e.g. F50).

## 1. Is there a free way to compile your own HDL for 1SX280?
- **No permanent free route.** Altera's no-cost Pro licences cover Agilex 3 and Agilex 5 E-series only (licensing guide 25.3/26.1).
  "Free mode" in Quartus Pro supports Cyclone 10 GX only. The 26.3 download page marks only the Cyclone 10 GX device
  package "FREE, no license file required"; the Stratix 10 package (15.2 GB) needs a licence.
- **30-day evaluation: yes.** Quartus Pro's License Setup dialog offers "Start the 30-day evaluation period with no license file",
  which Altera's guide says allows using the software for 30 days and generating a bitstream. The guide names no device limit.
  Expect it to be one per machine (a 2021 forum answer says so; Altera's page doesn't state it).
- Stratix 10 SX is still in Quartus Pro: 25.3 release notes list 1SX280H and 1SX280L with final compile and programming support;
  26.3 still offers the Stratix 10 device package.
- **Free forever:** the standalone "Quartus Prime Pro Edition Programmer and Tools" (1.8 GB). Stratix 10 bitstreams carry SDM
  firmware that is not in the .sof; the Programmer / Programming File Generator adds the firmware matching its release.
- Paid: SW-ONE-QUARTUS (Pro + Standard, perpetual, fixed or floating) through distributors. No public price found.
  Academic: FPGA University Program gives free academic licences (needs a university affiliation).
- oneAPI / OpenCL flows still call Quartus Pro to make the bitstream, so they don't get around the licence.

## 2. Free material you can study without compiling anything
- Altera publishes prebuilt GSRD images for the Stratix 10 SX SoC dev kit, device **1SX280HU2F50E1VGAS**, each release
  (e.g. releases.rocketboards.org/2024.11/gsrd/s10_htile_gsrd/: ghrd_1sx280hu2f50e1vgas.jic.tar.gz + SD image; Quartus 24.3).
  Older releases exist too. That is a free corpus of real 1SX280 configuration images across Quartus versions:
  good for the container format and the SDM firmware section. If your chip is also 1SX280HU2F50, it is the same die and package.
  Do not load these on the Gidel board: the dev kit's I/O plan would drive pins wired to other things.
- Mainline Linux, U-Boot and Arm Trusted Firmware support Stratix 10 SoC (HPS boot, SDM mailbox, FPGA manager for loading
  fabric images from Linux). That is open code, not Quartus, so it's fair game for learning the SDM mailbox protocol.
- Intel's BSDL for 1SX280 (boundary scan) and the published pin-out files.

## 3. Things you can do now with only free tools
1. Install Programmer and Tools. Scan the chain (jtagconfig) and confirm the IDCODE / part.
2. **Check the security eFuses first.** `quartus_pgm -c 1 -m jtag -o "ei;board.fuse;<device>"` writes the fuse state to a text
   file, including the owner public key hash. If Gidel (or a later owner) programmed an owner key, the SDM should accept only
   images signed with it, which would end any own-HDL plans for that board. Intel's security guide warns fuse writes are
   permanent; only read.
3. Back up the configuration flash (Gidel image) before writing anything.
4. Boundary-scan pin mapping with the BSDL and an open JTAG tool (UrJTAG, OpenOCD or a pyftdi script): toggle pins, watch
   DIMM socket contacts, QSFP/SFP low-speed pins, LEDs, headers. Builds the board map without any licence.
5. Optional, for the Arria 10 family: Cyclone 10 GX is free in Quartus Pro and is the same 20 nm generation as Arria 10,
   so an Arria-10-generation bitstream study (useful for the HawkEye) can start with no licence at all.

## 4. Using a 30-day evaluation well (clean-room, own designs only)
Prepare everything before starting the clock, so the 30 days are pure compile time:
- Scripted design generator (Python/Tcl) emitting small Verilog variants: empty design, one LUT with varying INIT,
  one FF with set/reset/enable variants, one I/O per standard/drive/termination, one M20K/MLAB, one DSP, PLL variants,
  HPS-enabled empty design (HPS-first and FPGA-first boot).
- For every compile keep: .sof, uncompressed and compressed .rbf (Programming File Generator), .jic, **SVF** (Altera's KB:
  Stratix 10 supports SVF for configuration in Quartus Pro; JAM/JBC is the recommended successor), reports, and the
  .pin / fitter placement report (your own design's report, not Quartus code).
- Unknown: how long a small 1SX280 compile takes. Plan for minutes each (a 2800 KLE device database is big), so maybe a
  few thousand compiles in 30 days on one machine, running jobs in parallel.

What the corpus can document:
- **JTAG configuration (high feasibility):** SVF files of your own designs spell out every JTAG instruction and data shift
  the SDM needs. That is enough to add Stratix 10 programming to openFPGALoader / OpenOCD (SVF replay first, then native).
- **Container format (medium):** diff images to separate the SDM firmware section (identical across designs from one
  Programmer release), I/O section, HPS boot section and fabric sections; find where compression and checksums sit.
  The firmware section is Intel-signed and has to stay an opaque blob that each user pulls from their own free
  Programmer install (don't redistribute it).
- **HPS boot (medium-high):** the HPS section carries U-Boot SPL and handoff data; with mainline U-Boot/ATF and the
  container format, an open tool could repackage your own SPL with a known-good fabric image.
- **Fabric bitstream for real P&R (low with 30 days):** LUT INIT, FF modes and I/O settings might map within the window.
  Routing (with HyperFlex registers in every routing segment) and sector layout need far more compiles; Mistral (Cyclone V)
  and Project X-Ray (7-series) took years with unlimited free tool access. Data-mining shipped device files is the fallback
  if stuck, per the clean-room rule used for the Stratix V work.

Read Quartus's licence terms on reverse engineering before starting; not yet checked.

## 5. Verdict
- Own HDL on the 1SX280 for free: only for 30 days. After that it needs a paid or academic licence.
- Open JTAG programming of Stratix 10: high feasibility (SVF + free Programmer for reference), worth doing as a first
  contribution.
- Open image packaging (reusing Intel's signed SDM firmware) and HPS boot: medium.
- An open synthesis/P&R/bitstream flow for Stratix 10: low, multi-year, needs ongoing Quartus access. Arria 10 via free
  Cyclone 10 GX is the more tractable "give back" target, and it matches the HawkEye.
- Board-specific risk to clear first, for free: the eFuse read in section 3.

## Sources
- Altera licensing guide, evaluating the software (25.1): https://www.intel.com/content/www/us/en/docs/programmable/683472/25-1/evaluating-the-software.html
- Same, 24.1 (full option table incl. free mode = Cyclone 10 GX only): https://www.intel.com/content/www/us/en/docs/programmable/683472/24-1/evaluating-the-software.html
- No-cost licences (25.3): https://www.intel.com/content/www/us/en/docs/programmable/683472/25-3/acquiring-free-no-cost-licenses.html
- Quartus Pro 26.3 Linux downloads: https://www.altera.com/downloads/fpga-development-tools/quartus-prime-pro-edition-design-software-version-26-3-linux
- Quartus Pro 25.3 final device support: https://www.intel.com/content/www/us/en/docs/programmable/683706/25-3/devices-with-final-device-support.html
- Stratix 10 config file format: https://www.intel.com/content/www/us/en/docs/programmable/683762/25-1/configuration-file-format-differences.html
- SDM firmware in generated bitstreams: https://www.intel.com/content/www/us/en/docs/programmable/683762/22-1/updating-the-sdm-firmware.html
- SVF support for Stratix 10 (Altera KB): https://community.altera.com/kb/knowledge-base/does-stratix%C2%AE-10-support-serial-vector-file-svf-file-for-configuration/346998
- Fuse examine command (Stratix 10 security guide): https://www.intel.com/content/www/us/en/docs/programmable/683642/21-4/security-setting-fuse-provisioning-s10-fm-dm.html
- Stratix 10 SX GSRD with prebuilt 1SX280HU2F50 images: https://altera-fpga.github.io/rel-24.3/embedded-designs/stratix-10/sx/soc/gsrd/ug-gsrd-s10sx-soc
- Licensing support centre (University Program): https://www.altera.com/support/licensing
- 30-day trial forum thread (2021): https://community.altera.com/discussions/quartus-prime/30-days-license-for-quartus-pro/307001/replies/307003
