# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutexattr_init.c

## Purpose
Initializes mutex attributes to a normal private stalled mutex.

## Important APIs/Data Structures
`__pthread_mutexattr_init`/`pthread_mutexattr_init`; writes `mutexkind`.

## Control Flow
Optionally clears padding when internal/public sizes differ and stores `PTHREAD_MUTEX_NORMAL`.

## Dependencies
Depends on `pthreadP.h` mutex attribute bit masks, scheduler FIFO priority helpers for ceiling APIs, errno, and POSIX mutex constants.

## Integration Points
Consumed by `pthread_mutex_init` to encode runtime mutex kind, pshared, robust, PI, PP, and ceiling state.

## Risks
Bit packing must stay synchronized with `pthread_mutex_init` and lock/unlock state machines. Invalid enum handling affects POSIX conformance.

## Test/Build Signals
Tests should round-trip every mutex attribute, reject invalid values, initialize mutexes from the attributes, and exercise resulting lock behavior.
