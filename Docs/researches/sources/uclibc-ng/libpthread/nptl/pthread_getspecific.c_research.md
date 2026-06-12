# Research: sources/uclibc-ng/libpthread/nptl/pthread_getspecific.c

## Purpose
Retrieves thread-specific data for a pthread key from the current thread's two-level TSD storage.

## Important APIs/Data Structures
Exports `__pthread_getspecific`, aliases `pthread_getspecific` and `__pthread_getspecific_internal`. Uses `THREAD_SELF->specific_1stblock`, optional second-level blocks, and `__pthread_keys[key].seq`.

## Control Flow
For small keys it directly indexes the embedded first block; for larger keys it validates the key range, computes first/second-level indexes, and returns NULL if the second-level block is absent. Non-NULL data is checked against the global key sequence; stale entries from deleted/reused keys are cleared and returned as NULL.

## Dependencies
Depends on `pthreadP.h`, TSD layout, and the global pthread key table.

## Integration Points
Pairs with key create/delete, setspecific, and thread-exit TSD destructor iteration in `pthread_create.c`.

## Risks
Sequence checks are essential to avoid returning values for deleted/reused keys. The fast first-block path assumes key validity below the second-level size and relies on matching key-table sequence on non-NULL values.

## Test/Build Signals
Tests should cover unset keys, set/get, delete/recreate sequence invalidation, high key indexes requiring allocation, and destructor cleanup.
