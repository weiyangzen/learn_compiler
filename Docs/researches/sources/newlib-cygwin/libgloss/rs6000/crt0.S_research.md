# Research: sources/newlib-cygwin/libgloss/rs6000/crt0.S

## Purpose
RS/6000/PowerPC startup for board targets, clearing BSS/SBSS, setting TOC-related state, calling `main`, and exiting.

## Important APIs/Data Structures
Exports `_start` and references `__bss_start`, `__sbss_start`, `_end`, `main`, `exit`, and `__atexit`. It uses TOC address constants and PowerPC registers for startup state.

## Control Flow
Startup establishes an address base, clears BSS and small BSS, calls `main`, and routes the return value to `exit`/termination support.

## Dependencies
Depends on `ppc-asm.h`, linker-defined section symbols, PowerPC ABI conventions, and board-specific exit support in the selected BSP.

## Integration Points
Used as `crt0.o` for MVME, Yellowknife, ADS, MBX, and related board libraries.

## Risks
Incorrect TOC or small-data setup can break global data before `main`; BSS boundaries are linker-script sensitive.

## Test/Build Signals
Board test links and BSS-zeroing/global-data smoke tests validate the startup path.
