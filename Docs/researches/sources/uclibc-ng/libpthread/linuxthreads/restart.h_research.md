# Research: sources/uclibc-ng/libpthread/linuxthreads/restart.h

## Purpose
Provides inline wrappers for waking and suspending LinuxThreads tasks, hiding whether the platform uses queued real-time signals or older signal/resume-count emulation.

## Important APIs/Data Structures
Defines `restart`, `suspend`, `and timedsuspend. These call __pthread_restart_new`, `__pthread_wait_for_restart_signal`, `__pthread_timedsuspend_new`, or the older function-pointer-based variants.

## Control Flow
At compile time, `__ASSUME_REALTIME_SIGNALS` is derived from `__NR_rt_sigaction`. Each wrapper dispatches to the new direct real-time implementation or to the older compatibility implementation.

## Dependencies
Includes `<signal.h>` and `<sys/syscall.h>`. The actual functions are implemented in `pthread.c`.

## Integration Points
Used by joins, semaphores, rwlocks, spinlocks, manager wakeups, and timed locking. This header is the common suspension contract for almost every blocking pthread primitive in this subset.

## Risks
The macro definition is compile-time and syscall-header dependent. A wrong choice changes signal queuing semantics and can introduce lost wakeups or stale timeout races.

## Test/Build Signals
Build with and without `__NR_rt_sigaction`. Exercise wakeups for join, sem_wait, rwlock waiters, timed waits, and cancellation to validate both dispatch paths.
