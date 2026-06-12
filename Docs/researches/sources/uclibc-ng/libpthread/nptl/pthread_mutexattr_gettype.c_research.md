# Research: sources/uclibc-ng/libpthread/nptl/pthread_mutexattr_gettype.c

## Purpose
Returns mutex type while masking off attribute flag bits.

## Important APIs/Data Structures
`pthread_mutexattr_gettype`; reads `mutexkind` without `PTHREAD_MUTEXATTR_FLAG_BITS`.

## Control Flow
Stores normal/recursive/errorcheck/adaptive kind and weak-aliases `pthread_mutexattr_getkind_np`.

## Dependencies
Depends on `pthreadP.h` mutex attribute bit masks, scheduler FIFO priority helpers for ceiling APIs, errno, and POSIX mutex constants.

## Integration Points
Consumed by `pthread_mutex_init` to encode runtime mutex kind, pshared, robust, PI, PP, and ceiling state.

## Risks
Bit packing must stay synchronized with `pthread_mutex_init` and lock/unlock state machines. Invalid enum handling affects POSIX conformance.

## Test/Build Signals
Tests should round-trip every mutex attribute, reject invalid values, initialize mutexes from the attributes, and exercise resulting lock behavior.
