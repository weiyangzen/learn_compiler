# Research: sources/newlib-cygwin/libgloss/sparc/crt0.S

## Purpose
This is the standalone SPARClite C runtime startup file for the Fujitsu demo-board style environment.

## Important APIs/Data Structures
It exports `_start`, `start`, and `_exit` through `SYM`. It references `__stack`, `__bss_start`, `_end`, trap handlers `win_ovf`, `win_unf`, hooks `hardware_init_hook` and `software_init_hook`, `main`, and `exit`.

## Control Flow
Startup sets the stack if `__stack` is nonzero, zeros BSS, copies PROM/trap vectors into SRAM, installs window overflow/underflow handlers, probes FPU enablement with a temporary trap, optionally calls hardware/software hooks, then calls `main` and C library `exit`. `_exit` falls through to `call 0` for ROM monitor return.

## Dependencies
It includes `asm.h` and depends on SPARC register-window mechanics, TBR/trap-vector layout, linker symbols, and board memory at `0x30000000`.

## Integration Points
This file is the default `crt0.o` in the SPARC libgloss build and relies on `salib.c` for trap-window handlers and board I/O support.

## Risks
Trap-vector copying and hard-coded SRAM addresses are board-specific. The data relocation block is disabled as broken, so linker layout must already place data correctly.

## Test/Build Signals
Build signals are successful assembly/link with `salib.c`. Runtime tests should verify BSS clearing, trap-window handling, optional init hooks, and `main` entry.
