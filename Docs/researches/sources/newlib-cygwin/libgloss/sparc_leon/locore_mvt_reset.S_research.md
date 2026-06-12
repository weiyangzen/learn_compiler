# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_mvt_reset.S

## Purpose
- Provides the hard-reset entry variant for multi-vector trap-table builds.

## Important APIs/Data Structures
- Exports `_hardreset` and `_hardreset_mvt_ram`.

## Control Flow
- The reset stub branches into the multi-vector startup/reset path expected by `locore_mvt.S`.

## Dependencies
- Depends on correct linker placement and the multi-vector locore symbols.

## Integration Points
- Selected by builds that need a reset vector distinct from the default locore implementation.

## Risks
- Wrong reset-vector linkage prevents the CPU from reaching common startup code.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
