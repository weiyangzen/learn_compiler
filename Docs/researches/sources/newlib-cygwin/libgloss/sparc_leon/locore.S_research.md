# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore.S

## Purpose
- Provides the main reset/startup and trap-table implementation for the default LEON boot path.

## Important APIs/Data Structures
- Exports `_trap_table`, `start`, `_start`, `_hardreset`, `_fpdis`, `_fpdis_svt`, `_nwindows`, `_nwindows_min1`, and `_leon_version`.

## Control Flow
- Reset runs weak custom hooks, installs TBR, cleans registers, initializes WIM/PSR state, calls `cpuinit`, and exposes trap entries for interrupts, window traps, FPU traps, flushes, and bad traps.

## Dependencies
- Depends on `head.h`, trap macros, low-level handlers, weak custom hook symbols, and SPARC privileged registers.

## Integration Points
- This is the earliest integration point for boot PROM execution, CPU init, trap dispatch, and later C runtime startup.

## Risks
- Trap table placement must be first/appropriately aligned for PROM use; incorrect TBR or WIM setup prevents all later code from running.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
