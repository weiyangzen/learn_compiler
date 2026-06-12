# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_svt.S

## Purpose
- Defines the compact single-vector trap-table front end.

## Important APIs/Data Structures
- Exports `_trap_table`, `_start_svt_weak`, and `start`.

## Control Flow
- The table supplies the initial SVT entry points and defers detailed dispatch to SVT dispatcher/reset companion files.

## Dependencies
- Depends on SPARC trap-table alignment and SVT-specific startup symbols.

## Integration Points
- Used by builds selecting single-vector trap dispatch rather than direct multi-vector entries.

## Risks
- Because this is the first trap table, missing companion SVT dispatcher symbols leave traps unresolved or routed to defaults.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
