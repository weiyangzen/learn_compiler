# Research: sources/valgrind/memcheck/tests/malloc2.c

## Purpose
Stress-tests allocation/free bookkeeping with a deterministic pseudo-random transaction stream, then triggers a use-after-free.

## Important APIs/data structures
Uses global `test_arr`, constants for transaction and array sizes, custom multiply-with-carry `myrandom`, `malloc`, `free`, and byte writes.

## Control flow
The array is initialized to null. Five hundred transactions randomly free existing entries or allocate and partially initialize new blocks. One remaining block is freed and immediately written through, then all remaining live blocks are freed.

## Dependencies
Depends only on standard C allocator APIs.

## Integration points
Provides Memcheck with a varied heap history before a deliberate invalid write, testing error descriptions after churn.

## Risks
The deterministic random sequence assumes at least one live allocation remains before the explicit use-after-free loop.

## Test/build signals
Memcheck should catch the write through `test_arr[i]` after the block has been freed.
