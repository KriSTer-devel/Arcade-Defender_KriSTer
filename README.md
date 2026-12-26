# Defender for KriSTer (AMD Kria KV260)

KV260 port of **Defender** (`defender`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Arcade
- **Status:** **VERIFIED LIVE HDMI PASS**
- **Live HDMI Output:** 292x240 @ 60.09 Hz, AXI_ERR=0
- **Test Media:** Defender arcade ROM set (MRA-packed) *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `850.000 MHz` (err `12.1023%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Arcade-Defender_MiSTer](https://github.com/MiSTer-devel/Arcade-Defender_MiSTer)
- **Upstream Commit:** `42bfefc8ab77`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_defender_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`defender.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/Arcade-Defender_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `42bfefc8ab77`:
   ```bash
   git clone https://github.com/MiSTer-devel/Arcade-Defender_MiSTer.git Arcade-Defender_KriSTer/upstream
   git -C Arcade-Defender_KriSTer/upstream checkout 42bfefc8ab77
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/Arcade-Defender_KriSTer/upstream"
   vivado -mode batch -source Arcade-Defender_KriSTer/kv260/build_defender_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/defender.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/Arcade-Defender_MiSTer`.
