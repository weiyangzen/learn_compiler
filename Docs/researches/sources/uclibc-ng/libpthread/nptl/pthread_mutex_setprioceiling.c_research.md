# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutex_setprioceiling.c

## Purpose
Changes the priority ceiling of a priority-protect mutex and returns the previous ceiling.

## Important APIs/Data Structures
`pthread_mutex_setprioceiling`; uses PP kind bits, `__lock`, TPP priority helpers, futex waits/wakes, and atomics.

## Control Flow
Validates PP kind and ceiling range, handles already-owned recursive/errorcheck cases, acquires the mutex's internal ceiling lock without applying PP protocol, optionally changes current thread priority, stores old ceiling, writes new ceiling bits, issues a barrier, wakes waiters, and returns status.

## Dependencies
Depends on `pthreadP.h`, mutex kind/ceiling masks, atomics, low-level futex helpers, and scheduler FIFO priority helpers where relevant.

## Integration Points
Complements mutex initialization and lock/unlock state machines, especially robust recovery and priority-protect protocols.

## Risks
Incorrect owner/kind checks can violate POSIX error behavior. Priority ceiling changes must avoid priority leaks and lost futex wakeups.

## Test/Build Signals
Tests should cover invalid kinds, robust recovery after `EOWNERDEAD`, busy destroy, PP ceiling get/set, old-ceiling reporting, and contended ceiling updates.
