# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/timer.h

## Purpose
- Declares timer-related constants and register contracts for LEON timer users.

## Important APIs/Data Structures
- Defines `timerevent_handler`, `struct timerevent`, comparison macros `GT_TIMESPEC`/`GT_TIMEVAL`, `MINUS_TIMEVAL`, and prototypes `leonbare_init_ticks` and `addtimer`.

## Control Flow
- The header's macros compare or subtract time values; timer implementation code maintains queues of `struct timerevent` and initializes hardware ticks.

## Dependencies
- Depends on `queue.h`, `<sys/time.h>`, and `clock.h` for `TAILQ_ENTRY`, `timespec`/`timeval`, and microsecond constants.

## Integration Points
- Supports `gettimeofday.c` timer initialization and any deferred timer-event layer built on `struct timerevent`.

## Risks
- `MINUS_TIMEVAL` assumes `src1 > src2` and is a statement macro, so callers must wrap it carefully in conditional contexts.

## Test/Build Signals
- Primary validation is a SPARC/LEON libgloss build, because many files rely on SPARC register-window assembly, trap-table placement, and target-specific ASIs that host compilers cannot execute.
- There are no unit-test hooks in this subset; useful smoke signals are successful assembly, link-time resolution of exported symbols, and a board/simulator boot that reaches console output and timer interrupts.
