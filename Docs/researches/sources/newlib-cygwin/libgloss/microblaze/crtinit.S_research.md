# Research: sources/newlib-cygwin/libgloss/microblaze/crtinit.S

## Purpose
Common MicroBlaze C runtime initializer.

## Important APIs/Data Structures
Exports `_crtinit`; uses BSS symbols `__sbss_start`, `__sbss_end`, `__bss_start`, `__bss_end`, and calls `_program_init`, `__init`, `main`, `__fini`, and `_program_clean`.

## Control Flow
Saves link register, clears small BSS and BSS, runs program and language initialization, calls `main(0,0,0)`, saves the return value, runs finalization and cleanup, restores link register, and returns the result to the startup file.

## Dependencies
Depends on linker symbols, program hooks, and compiler-provided init/fini functions.

## Integration Points
Shared by all MicroBlaze CRT startup variants.

## Risks
BSS loops assume word-aligned boundaries. Hook ordering affects constructors and board initialization.

## Test/Build Signals
Globals should be zeroed, constructors should run before `main`, destructors after `main`.
