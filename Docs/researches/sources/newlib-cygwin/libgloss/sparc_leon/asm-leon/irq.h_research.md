# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/irq.h

## Purpose
- Declares the LEON interrupt dispatch model, IRQ action chains, pending callbacks, and scheduler/ticker callbacks.

## Important APIs/Data Structures
- Defines `irqhandler`, `struct irqaction`, `struct irqmp_type`, `schedulehandler`, `tickerhandler`, `pendinghandler`, `struct pendingaction`, `catch_interrupt`, `chained_catch_interrupt`, and `leonbare_enable_irq`.

## Control Flow
- `leonbare_enable_irq` disables traps, updates the LEON3 IRQ mask, then restores traps; other declarations are implemented by interrupt and pending-action C files.

## Dependencies
- Depends on `leon.h`, `queue.h`, `leoncompat.h`, `leonstack.h`, and LEON3 IRQ controller globals.

## Integration Points
- This is the shared contract among trap assembly, `catch_interrupt.c`, `gettimeofday.c`, and the bare scheduler callbacks.

## Risks
- IRQ numbers index fixed 32-entry tables and hardware mask bits; unchecked invalid values can write incorrect interrupt-controller state.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
