# Research: sources/valgrind/helgrind/tests/sem_clockwait_np.c

## Purpose
This test is a `bug484480.c` variant that verifies Helgrind's handling of `sem_clockwait_np` as a synchronization edge.

## Important APIs/Data Structures
Global `result` and `sem` mirror the base semaphore test. The parent uses `sem_clockwait_np(&sem, CLOCK_REALTIME, 0, &ts, &ts_remain)` in a retry loop.

## Control Flow
`main()` initializes the semaphore, starts a worker that writes `result` and posts, then repeatedly clock-waits until the semaphore is acquired. It prints `result` and joins the worker.

## Dependencies
It depends on pthreads, POSIX semaphores, non-portable `sem_clockwait_np`, time structures, and configure detection.

## Integration Points
`Makefile.am` builds it only when `HAVE_SEM_CLOCKWAIT_NP` is true. It extends semaphore intercept coverage beyond `sem_wait` and `sem_timedwait`.

## Risks
The `_np` API is platform-specific and may have different timeout semantics. The call passes a short timespec and retries, so failures should eventually resolve after the child posts.

## Test/Build Signals
Expected stdout is `Finished!`; Helgrind should not report a race on `result`.
