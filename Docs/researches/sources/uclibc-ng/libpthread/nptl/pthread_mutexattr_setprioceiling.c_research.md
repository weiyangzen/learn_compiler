# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutexattr_setprioceiling.c

## Purpose
Sets priority ceiling in mutex attributes.

## Important APIs/Data Structures
`pthread_mutexattr_setprioceiling`; updates `PTHREAD_MUTEXATTR_PRIO_CEILING_MASK`.

## Control Flow
Initializes FIFO bounds, validates range and mask fit, then replaces ceiling bits.

## Dependencies
Depends on `pthreadP.h` mutex attribute bit masks, scheduler FIFO priority helpers for ceiling APIs, errno, and POSIX mutex constants.

## Integration Points
Consumed by `pthread_mutex_init` to encode runtime mutex kind, pshared, robust, PI, PP, and ceiling state.

## Risks
Bit packing must stay synchronized with `pthread_mutex_init` and lock/unlock state machines. Invalid enum handling affects POSIX conformance.

## Test/Build Signals
Tests should round-trip every mutex attribute, reject invalid values, initialize mutexes from the attributes, and exercise resulting lock behavior.
