# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_mutex.c

## Purpose
- Implements LEON bare-kernel mutex creation, lock/unlock, and wait-queue handling.

## Important APIs/Data Structures
- Uses `struct leonbare_mutex`, `LBTAILQ` mutex queues, thread state flags, and scheduler helpers from `leonbare_kernel.h`.

## Control Flow
- Lock acquisition either records ownership or queues/suspends the current thread; unlock transfers ownership or wakes waiters while protected by IRQ/kernel critical sections.

## Dependencies
- Depends on queue macros, context switching, kernel/debug headers, stack/trap state, and IRQ protection macros.

## Integration Points
- Integrates synchronization with scheduler queues so blocked threads leave ready queues and become runnable on unlock.

## Risks
- Mutex ownership and queue manipulation must be protected consistently; missed protection can corrupt run queues or wake the wrong thread.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
