# Research: sources/uclibc-ng/libpthread/nptl/sem_getvalue.c

## Purpose
Returns the current count stored in an unnamed or mapped semaphore object.

## Important APIs/Data Structures
Exports `sem_getvalue`; reads `struct new_sem.value` into the caller's `int *`.

## Control Flow
The function casts `sem_t *` to the internal semaphore layout, copies `value` to `*sval`, and returns zero. It contains an explicit note that parameter validation is not implemented.

## Dependencies
Depends on `semaphoreP.h` and public semaphore definitions.

## Integration Points
Reads state initialized by `sem_init` or named semaphore mapping code and modified by semaphore wait/post implementations outside this listed set.

## Risks
The raw value may be observed concurrently and no validation or locking is performed. Invalid `sem` or `sval` pointers can fault like many low-level libc APIs.

## Test/Build Signals
Tests should verify value after init and post/wait operations, including contended cases if the broader semaphore implementation tracks waiters separately.
