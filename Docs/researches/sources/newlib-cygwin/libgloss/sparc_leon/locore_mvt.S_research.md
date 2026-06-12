# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_mvt.S

## Purpose
- Defines the multi-vector trap table and startup vector layout for LEON.

## Important APIs/Data Structures
- Exports `_trap_table`, `start`, `_hardreset_mvt`, interrupt trap entries, window/FPU/flush trap entries, and related low-level handler symbols.

## Control Flow
- The trap table maps hardware trap slots directly to handler branches, including one slot per interrupt level through `TRAP_ENTRY_INTERRUPT`.

## Dependencies
- Depends on `head.h`, SPARC trap-table slot size rules, and shared low-level trap handlers.

## Integration Points
- Used when the runtime is built for multi-vector trapping instead of SVT dispatch.

## Risks
- Vector-table slots are instruction-count constrained; any slot drift breaks all subsequent vectors.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
