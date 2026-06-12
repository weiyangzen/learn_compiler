# Research: sources/newlib-cygwin/libgloss/microblaze/sim-pgcrtinit.S

## Purpose
Simulator profiling CRT initializer for MicroBlaze.

## Important APIs/Data Structures
Exports `_crtinit` with profiling and simulator-specific startup behavior.

## Control Flow
Combines simulator initialization with profiling setup, BSS clearing, constructor invocation, `main`, finalization, and cleanup.

## Dependencies
Depends on simulator CRT, profiling runtime symbols, linker BSS symbols, and program hooks.

## Integration Points
Selected for MicroBlaze simulator builds with profiling enabled.

## Risks
Requires both simulator and profiling support to be linked. Startup ordering must preserve profiling initialization before instrumented code needs it.

## Test/Build Signals
Simulator profiling runs should execute `main` and emit profiling data.
