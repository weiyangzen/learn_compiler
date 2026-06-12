# Research: sources/newlib-cygwin/libgloss/mcore/crt0.S

## Purpose
MCore startup code.

## Important APIs/Data Structures
`_start`, `_mainCRTStartup`, `_stack`, `__bss_start__`, `__bss_end__`, `_init`, `_fini`, `main`, `exit`.

## Control Flow
Loads stack pointer, zeros BSS, optionally runs ELF init/fini registration, calls `main(0,0,0)`, then calls `exit`.

## Dependencies
Depends on linker symbols, MCore calling convention, and ELF lifecycle symbols when `__ELF__` is set.

## Integration Points
First object in MCore executables, connecting linker layout to C runtime.

## Risks
BSS zeroing assumes word alignment and valid bounds; it discards `main` return value by passing zero to `exit`.

## Test/Build Signals
Build signal is `crt0.o`; runtime signal is entry into `main`.
