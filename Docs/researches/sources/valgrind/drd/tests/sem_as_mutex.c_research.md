# Research: sources/valgrind/drd/tests/sem_as_mutex.c

## Purpose
Regression test for semaphore behavior in `sem_as_mutex`, covering semaphore-as-mutex synchronization, named semaphores, or C++ wait wrappers.

## Important APIs/Data Structures
functions/methods: `main`, `thread_func`; state variables: `s_sem`, `s_d1`, `s_d2`, `s_d3`, `s_debug`, `s_do_printf`, `s_do_mutual_exclusion`, `main`, `optchar`, `threadid`.

## Control Flow
Program startup enters `main`, initializes the tested primitive/state, spawns or invokes worker code where applicable, waits/joins/cleans up, and exits with assertions or expected DRD output as the oracle. Local functions/classes visible in the file include `main`, `thread_func`.

## Dependencies
includes `<assert.h>`, `<stdio.h>`, `<pthread.h>`, `<semaphore.h>`, `<unistd.h>`; uses pthread, POSIX semaphores.

## Integration Points
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.

## Risks
timing-dependent sleeps can make race exposure or ordering nondeterministic on slow hosts.

## Test/Build Signals
registered in `Makefile.am` as a DRD test target or conditionally appended target; has `.vgtest` and/or expected-output artifacts listed for regression comparison.
