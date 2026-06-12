# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel.c

## Purpose
- Implements core LEON bare-kernel scheduler state initialization, queue rotation, tick accounting, and main-thread setup.

## Important APIs/Data Structures
- Defines global `struct leonbare_kernel leonbare_kernel`, `leonbare_sched_update`, `leonbare_thread_tick_callback`, `leonbare_thread_schedule_callback`, `_thread_main`, and `leonbare_thread_init`.

## Control Flow
- Scheduler update selects ready threads, rotates prepare queues into ready queues when needed, and marks the next runnable thread; tick callback decrements account credits and moves expired threads.

## Dependencies
- Depends on context-switch, kernel, debug, stack, trap, and IRQ headers plus timer init from `gettimeofday.c`.

## Integration Points
- Connects timer `ticker_callback` and IRQ return `schedule_callback` to bare-thread scheduling.

## Risks
- Run-queue manipulation assumes interrupts are disabled and queue invariants hold; corruption can strand all runnable threads.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
