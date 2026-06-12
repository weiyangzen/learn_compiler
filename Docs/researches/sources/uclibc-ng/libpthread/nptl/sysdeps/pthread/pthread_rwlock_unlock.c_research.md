# Research: sources/uclibc-ng/libpthread/nptl/sysdeps/pthread/pthread_rwlock_unlock.c

## Purpose
Implements a pthread read-write lock operation using reader/writer counters, queued waiter counters, low-level locks, and futex wakeups.

## Important APIs/data structures
Important rwlock fields include `__lock`, `__nr_readers`, `__readers_wakeup`, `__writer_wakeup`, `queued reader/writer counters`, `__writer`, `__shared`, `and __flags`.

## Control flow
Unlock distinguishes writer ownership from reader counts, clears or decrements state, then wakes a waiting writer or readers according to the queued counters and lock policy.

## Dependencies
Local includes/dependencies: `errno.h`, `sysdep.h`, `lowlevellock.h`, `pthread.h`, `pthreadP.h. It depends on pthreadP.h internal layouts and lowlevellock.h` futex primitives.

## Integration points
Exposed through `pthread_rwlock_*` APIs and tied to rwlock attribute flags, futex wake queues, and public `pthread_rwlock_t` layout.

## Risks
Lost wakeups, incorrect shared/private futex selection, or counter underflow can deadlock waiters under contention.

## Test/build signals
Build signal is successful libpthread compilation; runtime tests should exercise concurrent readers, writer exclusion, queued writer wakeups, timed timeout, and unlock handoff.
