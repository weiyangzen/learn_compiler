# Research: sources/newlib-cygwin/libgloss/rs6000/xil-crt0.S

## Purpose
Xilinx-specific PowerPC startup that initializes BSS/SBSS and small-data base registers before calling `main`.

## Important APIs/Data Structures
Exports `_start` and `_exit`; references `__sbss_start`, `__bss_start`, `_SDA_BASE_`, `_SDA2_BASE_`, and `main`.

## Control Flow
Startup loads small-data base addresses, clears small and normal BSS regions, calls `main`, then enters the target exit path.

## Dependencies
Depends on Xilinx linker scripts (`xilinx.ld`/`xilinx440.ld`) and PowerPC embedded ABI small-data conventions.

## Integration Points
Built into the Xilinx BSP startup set listed in the RS/6000 makefile.

## Risks
Small-data register initialization is ABI-critical; wrong linker symbols produce early global-data corruption.

## Test/Build Signals
Xilinx BSP links and programs using `.sdata`/`.sbss` globals are the relevant tests.
