# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_getprioceiling.c

## Purpose
Returns the current priority ceiling of a priority-protect mutex.

## Important APIs/Data Structures
`pthread_mutex_getprioceiling`; reads `__lock` ceiling bits.

## Control Flow
Rejects non-PP mutexes with `EINVAL`, extracts the ceiling mask, shifts it down, and stores it.

## Dependencies
Depends on `pthreadP.h`, mutex kind/ceiling masks, atomics, low-level futex helpers, and scheduler FIFO priority helpers where relevant.

## Integration Points
Complements mutex initialization and lock/unlock state machines, especially robust recovery and priority-protect protocols.

## Risks
Incorrect owner/kind checks can violate POSIX error behavior. Priority ceiling changes must avoid priority leaks and lost futex wakeups.

## Test/Build Signals
Tests should cover invalid kinds, robust recovery after `EOWNERDEAD`, busy destroy, PP ceiling get/set, old-ceiling reporting, and contended ceiling updates.
