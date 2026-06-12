# Research: sources/uclibc-ng/libpthread/nptl/pthread_rwlock_init.c

## Purpose
Initializes a pthread rwlock from optional attributes.

## Important APIs/Data Structures
`__pthread_rwlock_init`/`pthread_rwlock_init`; writes rwlock counters, flags, and shared futex mode.

## Control Flow
Selects default attrs when NULL, zeroes the rwlock, records writer-nonrecursive preference in `__flags`, and computes `__shared` so futex operations use the correct private/shared flag.

## Dependencies
Depends on `pthreadP.h`, low-level locks for try-lock implementations, rwlock attr layouts, futex feature macros, and current thread TID for writer ownership.

## Integration Points
Rwlock attrs feed `pthread_rwlock_init`; try-lock functions operate on the state used by blocking rdlock/wrlock/unlock implementations outside this listed set.

## Risks
Reader count overflow, writer preference, and process-shared futex mode must align with the rest of the rwlock implementation. Destroy performs no busy validation.

## Test/Build Signals
Tests should initialize attrs and locks, exercise try-read/write success and `EBUSY`, reader overflow where feasible, preference behavior, and process-shared mode.
