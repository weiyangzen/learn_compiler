# Research: sources/newlib-cygwin/libgloss/mep/sdram-crt0.S

## Purpose
MeP hardware startup variant that places vectors/cache setup for SDRAM use.

## Important APIs/Data Structures
Defines `NOSIM` and `UseSDRAM` before sharing the common startup implementation.

## Control Flow
Uses common startup while selecting external RAM vector bases and non-simulator exit behavior.

## Dependencies
Depends on `sim-crt0.S` and the linker/hardware memory map for SDRAM at the expected base.

## Integration Points
Built as an alternate CRT object for MeP programs intended to run from SDRAM.

## Risks
Incorrect SDRAM availability or base mapping breaks vector copying and startup. Exit loops rather than simulator traps.

## Test/Build Signals
Link map and boot test should show exception/interrupt vectors copied to external RAM.
