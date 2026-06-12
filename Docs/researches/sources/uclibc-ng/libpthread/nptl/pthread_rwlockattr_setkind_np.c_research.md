# Research: sources/uclibc-ng/libpthread/nptl/pthread_rwlockattr_setkind_np.c

## Purpose
Sets rwlock reader/writer preference kind.

## Important APIs/Data Structures
`pthread_rwlockattr_setkind_np`; writes `lockkind`.

## Control Flow
Validates reader, writer, and writer-nonrecursive preferences, stores valid values, and returns `EINVAL` otherwise.

## Dependencies
Depends on `pthreadP.h`, low-level locks for try-lock implementations, rwlock attr layouts, futex feature macros, and current thread TID for writer ownership.

## Integration Points
Rwlock attrs feed `pthread_rwlock_init`; try-lock functions operate on the state used by blocking rdlock/wrlock/unlock implementations outside this listed set.

## Risks
Reader count overflow, writer preference, and process-shared futex mode must align with the rest of the rwlock implementation. Destroy performs no busy validation.

## Test/Build Signals
Tests should initialize attrs and locks, exercise try-read/write success and `EBUSY`, reader overflow where feasible, preference behavior, and process-shared mode.
