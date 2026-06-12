# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/types.h

## Purpose
- Defines fixed-size integer aliases needed by LEON runtime headers.

## Important APIs/Data Structures
- Exports aliases such as `u64` used by `jiffies.h` and timekeeping code.

## Control Flow
- No runtime flow is present; it supplies portable type names for target headers.

## Dependencies
- Depends on compiler support for the underlying C integer widths.

## Integration Points
- Integrated wherever LEON headers need stable-width counters without pulling in heavier system headers.

## Risks
- Type width drift would corrupt timekeeping and hardware register assumptions.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
