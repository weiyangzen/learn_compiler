# Research: sources/uclibc-ng/libpthread/nptl/pthread_setspecific.c

## Purpose
Stores thread-specific data for the current thread under a pthread key, allocating second-level TSD blocks on demand.

## Important APIs/Data Structures
Exports `__pthread_setspecific`, aliases `pthread_setspecific` and `__pthread_setspecific_internal`. Uses `__pthread_keys`, per-thread `specific` pointers, `specific_1stblock`, and `specific_used`.

## Control Flow
It validates the key range and that the key sequence is live, selects the embedded first block or allocates a zeroed second-level block, records the current key sequence and value, sets the thread's `specific_used` flag when value is non-NULL, and returns `ENOMEM` or `EINVAL` for allocation/dead-key failures.

## Dependencies
Depends on `pthreadP.h`, calloc/free-capable memory allocation, TSD constants, and key table sequence semantics.

## Integration Points
Feeds `pthread_getspecific` and `__nptl_deallocate_tsd` destructor processing during thread exit.

## Risks
Allocation failure and key reuse races must preserve POSIX behavior. Setting NULL should still update the slot without unnecessarily marking destructor work.

## Test/Build Signals
Tests should cover first-block keys, high keys, deleted keys returning `EINVAL`, allocation failure paths where injectable, NULL values, and destructor invocation on thread exit.
