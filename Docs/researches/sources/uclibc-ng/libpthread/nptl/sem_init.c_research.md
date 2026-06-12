# Research: sources/uclibc-ng/libpthread/nptl/sem_init.c

## Purpose
Initializes an unnamed POSIX semaphore in user-provided storage.

## Important APIs/Data Structures
Exports `sem_init(sem_t *, int pshared, unsigned int value)` and writes `struct new_sem` fields `value`, `private`, and `nwaiters`.

## Control Flow
It rejects initial values greater than `SEM_VALUE_MAX` with `errno = EINVAL` and `-1`. Otherwise it maps the public `sem_t` to `struct new_sem`, stores the initial count, selects private futex optimization for process-private semaphores when available, clears waiter count, and returns success.

## Dependencies
Depends on `semaphoreP.h`, `lowlevellock.h`, kernel futex feature macros, TLS private-futex capability from NPTL initialization, and public semaphore limits.

## Integration Points
Provides the initial state used by semaphore wait/post functions outside this listed set and by `sem_getvalue`/`sem_destroy` here.

## Risks
The pshared-to-futex-private mapping must match kernel support. No structural validation is done later, so initialization layout must remain ABI-compatible with all semaphore operations.

## Test/Build Signals
Tests should initialize private and shared semaphores, reject oversized values, get the value, perform wait/post through the wider semaphore implementation, and destroy.
