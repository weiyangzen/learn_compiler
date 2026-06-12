# Research: sources/newlib-cygwin/libgloss/mep/simsdram-crt0.S

## Purpose
MeP simulator startup variant configured for SDRAM vector placement.

## Important APIs/Data Structures
Defines `UseSDRAM` before sharing common startup.

## Control Flow
Uses simulator exit behavior while selecting external RAM bases for exception and interrupt vector copying.

## Dependencies
Depends on `sim-crt0.S`, simulator memory map, and SDRAM-compatible linker placement.

## Integration Points
Alternate CRT for simulator tests of SDRAM-style boot layout.

## Risks
If simulator memory does not model external RAM at the expected base, vector copy and cache setup can fail.

## Test/Build Signals
Simulator boot should reach `main` and copied vectors should reside at the external RAM base.
