# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutexattr_setrobust.c

## Purpose
Sets robust/stalled behavior in mutex attributes.

## Important APIs/Data Structures
`pthread_mutexattr_setrobust`; updates `PTHREAD_MUTEXATTR_FLAG_ROBUST`.

## Control Flow
Validates robust enum values, sets or clears the robust flag, and weak-aliases the `_np` name.

## Dependencies
Depends on `pthreadP.h` mutex attribute bit masks, scheduler FIFO priority helpers for ceiling APIs, errno, and POSIX mutex constants.

## Integration Points
Consumed by `pthread_mutex_init` to encode runtime mutex kind, pshared, robust, PI, PP, and ceiling state.

## Risks
Bit packing must stay synchronized with `pthread_mutex_init` and lock/unlock state machines. Invalid enum handling affects POSIX conformance.

## Test/Build Signals
Tests should round-trip every mutex attribute, reject invalid values, initialize mutexes from the attributes, and exercise resulting lock behavior.
