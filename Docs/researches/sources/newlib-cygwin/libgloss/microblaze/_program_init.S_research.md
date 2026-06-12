# Research: sources/newlib-cygwin/libgloss/microblaze/_program_init.S

## Purpose
Default program initialization hook for MicroBlaze CRT.

## Important APIs/Data Structures
Defines `_program_init`.

## Control Flow
Called by `_crtinit` after BSS clearing and before language initializers and `main`.

## Dependencies
Depends on `crtinit.S` startup sequence.

## Integration Points
Override point for board-level initialization before application code.

## Risks
Default no-op initialization may be insufficient for hardware needing clocks, UART, or memory setup before constructors.

## Test/Build Signals
Programs should link without custom board init; custom overrides should run before `main`.
