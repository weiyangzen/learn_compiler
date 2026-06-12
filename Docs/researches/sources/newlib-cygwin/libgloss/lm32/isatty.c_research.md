# Research: sources/newlib-cygwin/libgloss/lm32/isatty.c

## Purpose
Provides the lm32 terminal-status wrapper, matching newlib's expected exported symbol while translating to that target's monitor, trap, or fallback behavior. LatticeMico32 libgloss startup and syscall support for simulator-hosted or bare-metal LM32 programs.

## Important APIs/Data Structures
Primary functions/entry labels: `_isatty`. Includes: `glue.h`.

## Control Flow
Control flow is intentionally narrow: the exported libc syscall symbol is entered, applies target-specific constants or minimal validation, invokes the monitor/trap/fallback behavior, and returns the target ABI result.

## Dependencies
Uses LM32 assembly conventions, `syscall.h`, linker-provided section symbols, and global `errno` updates from simulator return registers. Direct includes in this file are `glue.h`.

## Integration Points
Built by `lm32/Makefile.inc` into `crt0.o`, `sim.ld`, and `libgloss.a`. This file specifically satisfies the newlib `isatty` syscall surface for that target or fallback library.

## Risks
Main risk is semantic drift from the target monitor ABI or from newlib expectations for return values and exported symbol names.

## Test/Build Signals
The LM32 build should produce `crt0.o` and `libgloss.a`; simulator tests should show errno stored after `scall` services.
