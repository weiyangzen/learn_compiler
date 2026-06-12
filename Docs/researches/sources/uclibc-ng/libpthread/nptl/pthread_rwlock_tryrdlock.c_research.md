# Research: sources/uclibc-ng/libpthread/nptl/pthread_rwlock_tryrdlock.c

## Purpose
Attempts to acquire a read lock without blocking.

## Important APIs/Data Structures
`__pthread_rwlock_tryrdlock`/`pthread_rwlock_tryrdlock`; updates `__nr_readers`.

## Control Flow
Locks the internal rwlock lock, succeeds only when no writer is active and writer preference allows readers, increments reader count with overflow detection, unlocks, and returns `EBUSY` or `EAGAIN` as needed.

## Dependencies
Depends on `pthreadP.h`, low-level locks for try-lock implementations, rwlock attr layouts, futex feature macros, and current thread TID for writer ownership.

## Integration Points
Rwlock attrs feed `pthread_rwlock_init`; try-lock functions operate on the state used by blocking rdlock/wrlock/unlock implementations outside this listed set.

## Risks
Reader count overflow, writer preference, and process-shared futex mode must align with the rest of the rwlock implementation. Destroy performs no busy validation.

## Test/Build Signals
Tests should initialize attrs and locks, exercise try-read/write success and `EBUSY`, reader overflow where feasible, preference behavior, and process-shared mode.
