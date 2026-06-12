# Research: sources/newlib-cygwin/libgloss/sparc_leon/catch_interrupt.c

## Purpose
- Implements the primary chained interrupt dispatcher for 32 LEON IRQ sources.

## Important APIs/Data Structures
- Defines `_irqtbl`, `_oirqtbl`, `catch_interrupt`, `chained_catch_interrupt`, `handler_irq`, `schedule_callback`, `handler_irq_pre`, `handler_irq_post`, `inirq`, and `no_inirq_check`.

## Control Flow
- Handlers are installed into per-IRQ chains; `handler_irq` resolves extended IRQMP sources, walks the chain, prevents nested same-IRQ entry unless configured otherwise, and calls optional pre/post hooks.

## Dependencies
- Depends on `leonstack.h`, `irq.h`, and the `irqmp` state initialized by low-level CPU init.

## Integration Points
- Trap assembly calls `handler_irq`; timers and drivers register `struct irqaction` nodes through the exported APIs.

## Risks
- `catch_interrupt` reads `_irqtbl[irq]` before validating `irq >= 32`, so invalid IRQ inputs are risky.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
