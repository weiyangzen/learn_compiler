# Research: sources/valgrind/none/tests/sigsusp.c

## Purpose
Tests process exit while another thread is blocked in `sigsuspend`, exercising Valgrind's thread/signal shutdown path.

## Important APIs/Data Structures
Thread function `t_fn()` fills a signal mask and calls `sigsuspend(&mask)`. `main()` creates one pthread and exits after a one-second sleep.

## Control Flow
Control flow is intentionally simple: worker blocks in `sigsuspend`; main sleeps long enough for the block to happen, then exits the process without joining the thread.

## Dependencies
Depends on `<stdlib.h>`, `<pthread.h>`, `<unistd.h>`, `<stdio.h>`, and `<signal.h>`, plus pthread link support.

## Integration Points
Generic none regression for thread cancellation/process-exit behavior while a syscall is suspended by signal mask state.

## Risks
The one-second sleep is a timing assumption. The worker is not joined, which is intentional but may interact with leak/thread checkers in other contexts.

## Test/Build Signals
Passing run exits cleanly without hanging. Build requires pthread support.
