# Research: sources/newlib-cygwin/libgloss/sparc_leon/locore_svtdisp.S

## Purpose
- Implements the full single-vector trap dispatcher table and extension vectors.

## Important APIs/Data Structures
- Exports `_trap_table`, `trap_table`, `svt_trap_table_ext`, `svt_trap_table_ext_end`, `_start_svt_real`, `_leonbare_irq_entry_svt`, `_irqcall_svt`, `_flush_windows_svt`, `_srmmu_fault_svt`, and FPU/window trap symbols.

## Control Flow
- The dispatcher identifies trap causes and routes core traps, IRQs, flush calls, FPU traps, and extension entries to their handlers.

## Dependencies
- Depends on `head.h`, SPARC trap layout, SVT extension table sizing, and low-level handler symbols.

## Integration Points
- Works with `catch_interrupt_svt.c` so C code can patch or install handlers into SVT extension entries.

## Risks
- The extension table bounds are used by C installer code; changing the table without updating installer assumptions risks out-of-range patching.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
