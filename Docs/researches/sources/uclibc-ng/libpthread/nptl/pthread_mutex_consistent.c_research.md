# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_consistent.c

## Purpose
Marks a robust mutex recovered after owner death as consistent.

## Important APIs/Data Structures
`pthread_mutex_consistent` and weak `_np` alias; checks robust kind and `__owner == PTHREAD_MUTEX_INCONSISTENT`.

## Control Flow
Returns `EINVAL` unless the mutex is robust and currently inconsistent; otherwise stores the current thread TID as owner and returns success.

## Dependencies
Depends on `pthreadP.h`, mutex kind/ceiling masks, atomics, low-level futex helpers, and scheduler FIFO priority helpers where relevant.

## Integration Points
Complements mutex initialization and lock/unlock state machines, especially robust recovery and priority-protect protocols.

## Risks
Incorrect owner/kind checks can violate POSIX error behavior. Priority ceiling changes must avoid priority leaks and lost futex wakeups.

## Test/Build Signals
Tests should cover invalid kinds, robust recovery after `EOWNERDEAD`, busy destroy, PP ceiling get/set, old-ceiling reporting, and contended ceiling updates.
