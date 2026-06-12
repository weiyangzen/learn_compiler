# Research: sources/newlib-cygwin/libgloss/sparc_leon/catch_interrupt_pending.c

## Purpose
- Implements a small deferred-callback queue protected by trap disabling.

## Important APIs/Data Structures
- Exports `add_pending`, `get_pending`, and `process_pending`, operating on `struct pendingaction` nodes.

## Control Flow
- `add_pending` appends under disabled traps; `get_pending` removes the head under disabled traps; `process_pending` drains and invokes handlers.

## Dependencies
- Depends on `TAILQ` macros from `queue.h` through `irq.h` and on `leonbare_disable_traps`/`leonbare_enable_traps`.

## Integration Points
- Provides a way for interrupt or kernel paths to defer work outside the immediate IRQ handler.

## Risks
- Handlers are invoked without queue protection after removal, so callers must manage node lifetime and reentrancy.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
