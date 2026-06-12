# Research: sources/newlib-cygwin/libgloss/sparc_leon/irqtrap.S

## Purpose
- Implements the standard LEON IRQ trap entry path from assembly into C interrupt dispatch.

## Important APIs/Data Structures
- Exports `_leonbare_irq_entry`, `__leonbare_irq_entry_svt`, `nestedirq`, and `nestcount`; calls `handler_irq` and references `_irqtbl`/`fpustate_current`.

## Control Flow
- The path builds a trap frame, tracks nesting, calls C `handler_irq`, restores state, and returns through SPARC trap return mechanics.

## Dependencies
- Depends on `etrap.S`/trap frame macros, `leonstack.h`, `winmacros.h`, and C interrupt tables.

## Integration Points
- This is the hardware-to-C bridge for IRQ dispatch in non-fast builds.

## Risks
- Nested interrupt accounting and trap-frame restoration must stay balanced or later returns/scheduling callbacks misbehave.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
