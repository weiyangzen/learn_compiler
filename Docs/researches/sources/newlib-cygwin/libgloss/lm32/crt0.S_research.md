# Research: sources/newlib-cygwin/libgloss/lm32/crt0.S

## Purpose
Architecture startup assembly for this target family, responsible for reset/start entry, section initialization, and handoff to C runtime/main. LatticeMico32 libgloss startup and syscall support for simulator-hosted or bare-metal LM32 programs.

## Important APIs/Data Structures
Primary functions/entry labels: `_start`.

## Control Flow
Startup flow begins at the exported start symbol, initializes stack/data/BSS and constructor hooks as required, prepares `argc`/`argv`/`environ` where supported, calls `main`, and routes the return value to `exit` or `_exit`.

## Dependencies
Uses LM32 assembly conventions, `syscall.h`, linker-provided section symbols, and global `errno` updates from simulator return registers. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `lm32/Makefile.inc` into `crt0.o`, `sim.ld`, and `libgloss.a`.

## Risks
Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The LM32 build should produce `crt0.o` and `libgloss.a`; simulator tests should show errno stored after `scall` services.
