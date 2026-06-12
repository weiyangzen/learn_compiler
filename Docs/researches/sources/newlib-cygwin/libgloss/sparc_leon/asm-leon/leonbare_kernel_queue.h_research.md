# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/leonbare_kernel_queue.h

## Purpose
- Implements LEON bare-kernel tail-queue macros that route pointer reads/writes through uncached access helpers.

## Important APIs/Data Structures
- Defines `LBTAILQ_HEAD`, `LBTAILQ_ENTRY`, `LBTAILQ_INIT`, `LBTAILQ_INSERT_HEAD`, `LBTAILQ_INSERT_TAIL`, `LBTAILQ_REMOVE`, `LBTAILQ_FIRST`, `LBTAILQ_NEXT`, and related predicates.

## Control Flow
- Queue operations update head, tail, next, and previous pointers using `LEONBARE_KERNEL_GETU32P`/`SETU32P` wrappers to avoid stale cached scheduler state.

## Dependencies
- Depends on macros from `leonbare_kernel.h`; it mirrors BSD tail queues but changes memory access semantics.

## Integration Points
- Used by thread queues, mutex queues, all-thread lists, and all-mutex lists inside the bare scheduler.

## Risks
- The macros evaluate arguments multiple times and depend on exact pointer types; misuse can produce hard-to-debug list corruption in critical sections.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
