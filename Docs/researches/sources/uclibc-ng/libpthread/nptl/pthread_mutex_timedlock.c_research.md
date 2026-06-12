# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_timedlock.c

## Purpose
Implements timed mutex acquisition for all supported mutex types, including robust, PI, and PP variants with absolute timeout handling.

## Important APIs/Data Structures
Exports `pthread_mutex_timedlock`. It updates the same mutex ownership/count/user fields as `pthread_mutex_lock` and uses `struct timespec` absolute deadlines.

## Control Flow
Simple mutex kinds call `lll_timedlock`, with recursive and error-check special cases. Adaptive mutexes spin first on SMP and then fall back to timed wait. Robust paths handle owner-death recovery and timed robust futex waits. PI paths call `FUTEX_LOCK_PI` with the timeout and emulate timeout delay for some fatal owner cases. PP paths enforce ceiling, raise priority, convert absolute time to relative futex waits, and roll back priority on timeout or invalid timespec.

## Dependencies
Depends on low-level timed lock/futex helpers, time64 conversion helpers when enabled, `pthreadP.h`, atomics, non-cancel sleep helpers, and TPP helpers.

## Integration Points
Complements lock/trylock/unlock and participates in robust mutex recovery and priority protocols established by mutex attributes and initialization.

## Risks
Timeout conversion, invalid `tv_nsec` validation timing, PI futex error paths, and priority rollback are high risk. POSIX requires no timeout validation if the lock can be acquired immediately, which this file preserves for simple paths.

## Test/Build Signals
Tests should cover immediate success with invalid abstime, real timeout, robust owner death, `ENOTRECOVERABLE`, PI timeout paths, PP ceiling errors, and time64 builds.
