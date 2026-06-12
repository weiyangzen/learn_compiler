# Research: sources/uclibc-ng/libpthread/nptl/pthread_key_create.c

## Purpose
Allocates a pthread TSD key and records its optional destructor in the global key table.

## Important APIs/Data Structures
Exports `__pthread_key_create`, aliases `pthread_key_create` and `__pthread_key_create_internal`. Uses `__pthread_keys[PTHREAD_KEYS_MAX]`, key sequence numbers, and atomics.

## Control Flow
The function scans the key table for an unused slot, atomically claims it by changing the sequence/live state, stores the destructor, writes the key index to the caller, and returns `EAGAIN` if no key is available.

## Dependencies
Depends on `pthreadP.h`, atomics, and internal key table layout.

## Integration Points
Created keys are consumed by setspecific/getspecific and by thread-exit destructor iteration.

## Risks
Concurrent key creation/deletion relies on sequence number correctness. Failing to update destructor and sequence atomically enough can expose stale data or miss destructors.

## Test/Build Signals
Tests should exhaust keys, create keys concurrently, set destructors, delete/recreate keys, and verify old per-thread values are invalidated.
