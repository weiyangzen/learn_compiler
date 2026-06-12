# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/param.h

## Purpose
- Defines core timing parameters for the LEON bare runtime.

## Important APIs/Data Structures
- Exports `HZ` as the internal kernel timer frequency and `CLOCK_TICK_RATE` as the underlying tick rate.

## Control Flow
- No runtime flow is implemented; constants are consumed at compile time by clock and timer code.

## Dependencies
- Has no external include dependencies beyond its include guard.

## Integration Points
- Feeds `clock.h`, `jiffies.h`, and `gettimeofday.c` calculations for tick reload and time conversion.

## Risks
- Changing either constant changes scheduler quantum accounting and wall-clock conversion across the runtime.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
