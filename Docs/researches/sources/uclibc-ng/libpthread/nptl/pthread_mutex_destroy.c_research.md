# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_destroy.c

## Purpose
Destroys a mutex by rejecting busy non-robust mutexes and poisoning the kind field.

## Important APIs/Data Structures
`__pthread_mutex_destroy`/`pthread_mutex_destroy`; reads `__kind` and `__nusers`.

## Control Flow
Returns `EBUSY` for non-robust mutexes with users, sets `__kind = -1`, and returns success.

## Dependencies
Depends on `pthreadP.h`, mutex kind/ceiling masks, atomics, low-level futex helpers, and scheduler FIFO priority helpers where relevant.

## Integration Points
Complements mutex initialization and lock/unlock state machines, especially robust recovery and priority-protect protocols.

## Risks
Incorrect owner/kind checks can violate POSIX error behavior. Priority ceiling changes must avoid priority leaks and lost futex wakeups.

## Test/Build Signals
Tests should cover invalid kinds, robust recovery after `EOWNERDEAD`, busy destroy, PP ceiling get/set, old-ceiling reporting, and contended ceiling updates.
