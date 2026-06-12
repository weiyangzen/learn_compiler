# Research: sources/newlib-cygwin/libgloss/microblaze/sim-crtinit.S

## Purpose
Simulator-specific MicroBlaze CRT initializer.

## Important APIs/Data Structures
Exports `_crtinit` with simulator-adjusted initialization sequence.

## Control Flow
Clears BSS, runs program/language initialization, calls `main`, runs finalization/cleanup, and returns the result to simulator startup.

## Dependencies
Depends on the same linker and runtime symbols as `crtinit.S`, with simulator-specific assumptions.

## Integration Points
Used by MicroBlaze simulator CRT objects.

## Risks
Differences from hardware startup can hide board initialization bugs. BSS boundaries still need correct linker symbols.

## Test/Build Signals
Simulator programs should reach `main`, clear BSS, and exit cleanly.
