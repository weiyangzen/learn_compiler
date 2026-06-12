# Research: sources/uclibc-ng/libpthread/nptl/pthread_key_delete.c

## Purpose
Deletes a pthread TSD key by advancing its sequence in the global key table so per-thread values become stale.

## Important APIs/Data Structures
Exports `pthread_key_delete`; operates on `__pthread_keys[key].seq` and destructor field.

## Control Flow
It validates the key range and live sequence, atomically marks the key unused by incrementing/toggling the sequence, clears or leaves destructor state according to internal layout, and returns `EINVAL` for invalid or already-deleted keys.

## Dependencies
Depends on `pthreadP.h`, atomics, and TSD key table encoding.

## Integration Points
Sequence changes are observed by `pthread_getspecific`, `pthread_setspecific`, and `__nptl_deallocate_tsd` to ignore stale per-thread values.

## Risks
Deletion does not run destructors for existing values; user code must manage them. Sequence wrap or race bugs can make stale values visible to reused keys.

## Test/Build Signals
Tests should delete live keys, reject invalid/deleted keys, recreate keys, and verify old thread-specific values no longer read back.
