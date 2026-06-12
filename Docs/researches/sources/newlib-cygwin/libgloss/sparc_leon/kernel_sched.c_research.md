# Research: sources/newlib-cygwin/libgloss/sparc_leon/kernel_sched.c

## Purpose
- Implements explicit scheduler entry points that decide whether and how to switch LEON bare threads.

## Important APIs/Data Structures
- Defines scheduler functions such as `leonbare_sched` and related schedule-needed controls declared in `leonbare_kernel.h`.

## Control Flow
- The scheduler compares current/next thread state, enters protected kernel context, and invokes low-level context switching when a different runnable thread is selected.

## Dependencies
- Depends on context-switch declarations, kernel state, debug helpers, stack/trap headers, and IRQ state.

## Integration Points
- Called from IRQ-return scheduling callbacks, blocking operations, and explicit yield-style paths.

## Risks
- Calling the scheduler while already in protected kernel context or with inconsistent `LEONBARE_KR_NEXT` can deadlock or switch to an invalid thread.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
