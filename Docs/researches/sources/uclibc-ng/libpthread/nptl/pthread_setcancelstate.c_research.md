# Research: sources/uclibc-ng/libpthread/nptl/pthread_setcancelstate.c

## Purpose
Sets the calling thread's cancelability state while optionally returning the previous setting.

## Important APIs/Data Structures
Exports `__pthread_setcancelstate` and aliases `pthread_setcancelstate`. Operates on `THREAD_SELF->cancelhandling` using `CANCELSTATE_BITMASK` or `CANCELTYPE_BITMASK`.

## Control Flow
Validates the requested enum, reads the current cancellation word, computes a new bit pattern, stores the old public value if requested, uses a compare/exchange loop to update atomically, and immediately enters cancellation if the new state enables a pending asynchronous cancellation.

## Dependencies
Depends on `pthreadP.h`, atomics, cancellation bit masks, and `__do_cancel` unwind support.

## Integration Points
Works with `pthread_cancel`, `pthread_testcancel`, libc cancellation-point wrappers, and the SIGCANCEL handler installed during initialization.

## Risks
Concurrent cancellation requests can race with state changes, so the compare/exchange loop must preserve unrelated bits. Immediate async cancellation must set result correctly for type changes.

## Test/Build Signals
Tests should cover valid transitions, old-value reporting, invalid enum `EINVAL`, pending deferred cancellation becoming active, and async cancellation races.
