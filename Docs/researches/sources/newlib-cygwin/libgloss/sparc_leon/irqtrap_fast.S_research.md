# Research: sources/newlib-cygwin/libgloss/sparc_leon/irqtrap_fast.S

## Purpose
- Implements the optimized LEON IRQ entry path with fast trap setup and scheduler callback support.

## Important APIs/Data Structures
- Exports `_leonbare_irq_entry`, `__leonbare_irq_entry_svt`, `nestedirq`, `fastirq`, and `nestcount`; calls `handler_irq` and consults scheduling callbacks.

## Control Flow
- It uses fast trap-frame setup, dispatches the IRQ, handles nesting counters, and can trigger scheduler work on return from interrupt.

## Dependencies
- Depends on `etrap_fast.S`, FPU state globals, IRQ handler tables, and scheduler/ticker callback contracts.

## Integration Points
- Used when lower interrupt latency is preferred and the rest of the kernel expects fast trap-frame layout.

## Risks
- Fast IRQ paths are more layout-sensitive; mismatched C expectations for `pt_regs` or scheduling state can corrupt preemption.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
