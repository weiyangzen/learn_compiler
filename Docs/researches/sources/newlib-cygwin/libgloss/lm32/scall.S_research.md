# Research: sources/newlib-cygwin/libgloss/lm32/scall.S

## Purpose
LM32 syscall assembly veneers that load service numbers, execute `scall`, store errno, and return results. LatticeMico32 libgloss startup and syscall support for simulator-hosted or bare-metal LM32 programs.

## Important APIs/Data Structures
Primary functions/entry labels: `_write`, `_read`, `_open`, `_close`, `_lseek`, `_fstat`, `_stat`, `_link`, `_unlink`, `_exit`. Includes: `syscall.h`.

## Control Flow
Each LM32 veneer loads `r8` with a `SYS_*` selector, executes `scall`, stores returned errno from `r3` into global `errno`, and returns with the result left in `r1`.

## Dependencies
Uses LM32 assembly conventions, `syscall.h`, linker-provided section symbols, and global `errno` updates from simulator return registers. Direct includes in this file are `syscall.h`. Assembly syntax and register names are part of the target ABI, so assembler compatibility is a direct dependency.

## Integration Points
Built by `lm32/Makefile.inc` into `crt0.o`, `sim.ld`, and `libgloss.a`.

## Risks
Syscall numbers, register conventions, and trap return/errno conventions must match the simulator or monitor exactly. Assembly changes are ABI-sensitive and can silently corrupt startup state, saved registers, or return paths.

## Test/Build Signals
The LM32 build should produce `crt0.o` and `libgloss.a`; simulator tests should show errno stored after `scall` services.
