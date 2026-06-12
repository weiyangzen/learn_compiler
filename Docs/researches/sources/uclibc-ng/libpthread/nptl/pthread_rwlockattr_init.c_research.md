# Research: sources/uclibc-ng/libpthread/nptl/pthread_rwlockattr_init.c

## Purpose
Initializes rwlock attributes to default preference and process-private sharing.

## Important APIs/Data Structures
`pthread_rwlockattr_init`; writes `lockkind` and `pshared`.

## Control Flow
Sets `PTHREAD_RWLOCK_DEFAULT_NP` and `PTHREAD_PROCESS_PRIVATE`.

## Dependencies
Depends on `pthreadP.h`, low-level locks for try-lock implementations, rwlock attr layouts, futex feature macros, and current thread TID for writer ownership.

## Integration Points
Rwlock attrs feed `pthread_rwlock_init`; try-lock functions operate on the state used by blocking rdlock/wrlock/unlock implementations outside this listed set.

## Risks
Reader count overflow, writer preference, and process-shared futex mode must align with the rest of the rwlock implementation. Destroy performs no busy validation.

## Test/Build Signals
Tests should initialize attrs and locks, exercise try-read/write success and `EBUSY`, reader overflow where feasible, preference behavior, and process-shared mode.
