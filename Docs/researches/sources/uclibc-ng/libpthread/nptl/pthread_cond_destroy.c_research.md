# Research: sources/uclibc-ng/libpthread/nptl/pthread_cond_destroy.c

## Purpose
Destroys a condition variable by verifying no unwoken waiters remain and waiting for already-woken waiters to stop using the condvar storage.

## Important APIs/Data Structures
Exports `__pthread_cond_destroy` and weak-aliases `pthread_cond_destroy`. It reads `pthread_cond_t.__data` sequence counters, waiter count, associated mutex pointer, and internal lock.

## Control Flow
The function locks the condvar internal lock with private/shared selection, returns `EBUSY` if total waiters exceed wakeups, marks `__total_seq` as destroying, wakes associated mutex futex waiters if needed, waits on `__nwaiters` while high waiter-count bits indicate active waiters, and returns success once the structure is no longer in use.

## Dependencies
Depends on `pthreadP.h`, low-level locks/futex waits, `COND_NWAITERS_SHIFT`, and mutex pshared helpers.

## Integration Points
Interlocks with condvar wait/signal/broadcast implementations outside this file and with mutex futex state when waiters have been requeued.

## Risks
Destroy races can deadlock or permit reuse while waiters still touch memory. The sentinel `-1ULL` and associated mutex wake are compatibility-sensitive.

## Test/Build Signals
Tests should destroy unused condvars, destroy with active waiters expecting `EBUSY`, destroy after broadcast with slow waiters, and cover process-shared condvars.
