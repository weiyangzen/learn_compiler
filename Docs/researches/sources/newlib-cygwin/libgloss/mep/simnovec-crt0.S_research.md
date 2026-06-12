# Research: sources/newlib-cygwin/libgloss/mep/simnovec-crt0.S

## Purpose
MeP simulator startup variant without vector table setup.

## Important APIs/Data Structures
Defines `NOVEC` before sharing common startup.

## Control Flow
Runs `_start` initialization but bypasses the exception/interrupt vector copy and table emission sections guarded by `NOVEC`.

## Dependencies
Depends on `sim-crt0.S` common startup and external environment-provided vectors.

## Integration Points
Useful for simulator configurations where vector tables are supplied separately or not needed.

## Risks
Exceptions/interrupts will not use the default tables from this runtime. Any trap before external vector setup may fail.

## Test/Build Signals
Build should omit vector table sections; runtime should still reach `main` under simulator.
