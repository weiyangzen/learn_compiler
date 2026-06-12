# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/head.h

## Purpose
- Defines compact trap-table entry macros for interrupt and synchronous trap dispatch on SPARC LEON.

## Important APIs/Data Structures
- Exports `TRAP_ENTRY_INTERRUPT(int_level)` and `TRAP_ENTRY(H)`, which populate `%l0`/`%l3` with PSR/WIM and branch to the common handler.

## Control Flow
- Generated trap slots read `%psr`, read `%wim`, optionally put the interrupt level in `%l7`, and branch to `leonbare_irq_entry` or a supplied handler.

## Dependencies
- Depends directly on SPARC register naming and trap-table instruction layout; no C dependencies are present.

## Integration Points
- Included by startup/trap-table assembly such as `locore.S` and `locore_mvt.S`.

## Risks
- Each trap-table slot has strict size and delay-slot constraints; adding instructions can corrupt adjacent vector entries.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
