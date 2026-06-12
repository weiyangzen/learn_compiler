# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutexattr_setprotocol.c

## Purpose
Sets priority protocol in mutex attributes.

## Important APIs/Data Structures
`pthread_mutexattr_setprotocol`; updates protocol bits.

## Control Flow
Accepts `PTHREAD_PRIO_NONE`, `PTHREAD_PRIO_INHERIT`, or `PTHREAD_PRIO_PROTECT`, and rejects others with `EINVAL`.

## Dependencies
Depends on `pthreadP.h` mutex attribute bit masks, scheduler FIFO priority helpers for ceiling APIs, errno, and POSIX mutex constants.

## Integration Points
Consumed by `pthread_mutex_init` to encode runtime mutex kind, pshared, robust, PI, PP, and ceiling state.

## Risks
Bit packing must stay synchronized with `pthread_mutex_init` and lock/unlock state machines. Invalid enum handling affects POSIX conformance.

## Test/Build Signals
Tests should round-trip every mutex attribute, reject invalid values, initialize mutexes from the attributes, and exercise resulting lock behavior.
