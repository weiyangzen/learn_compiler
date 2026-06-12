# Research: sources/valgrind/helgrind/tests/sem_timedwait.c

## Purpose
This test is a `bug484480.c` variant for `sem_timedwait`, validating that timed semaphore acquisition synchronizes with `sem_post`.

## Important APIs/Data Structures
Global `result` is written by the worker before `sem_post`. The parent computes a near-future `struct timespec ts` using `clock_gettime(CLOCK_REALTIME, &ts)` and loops on `sem_timedwait`.

## Control Flow
`main()` initializes the semaphore, starts the worker, computes a timeout, retries `sem_timedwait` until it succeeds, prints `result`, and joins.

## Dependencies
It depends on pthreads, POSIX semaphores, `clock_gettime`, stdio, stdlib, and configure support for `sem_timedwait`.

## Integration Points
`Makefile.am` builds it under `HAVE_SEM_TIMEDWAIT`. It complements `bug484480.c` and `sem_clockwait_np.c` for semaphore wrapper coverage.

## Risks
The code increments `tv_nsec` without normalizing overflow, but the short addition is intended only as a retry timeout and usually remains valid. If the timeout expires before the post, the loop tries again.

## Test/Build Signals
Expected stdout is `Finished!`, and Helgrind should accept the semaphore edge before the parent reads `result`.
