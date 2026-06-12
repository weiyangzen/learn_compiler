# Research: sources/valgrind/helgrind/tests/tc19_shadowmem.c

## Purpose
This large stress test verifies Helgrind shadow-memory precision for conflicting accesses at 8-, 16-, 32-, and 64-bit granularities. It repeatedly creates exactly one unprotected write at varying offsets while all other writes are protected by a mutex.

## Important APIs/Data Structures
`Info` carries a worker function pointer, byte array, first/last offsets, and the skipped offset. Worker functions `child8`, `child16`, `child32`, and `child64` write one unprotected value at `skipoff` and write all other aligned positions under mutex `mx`. `steer()` is a generated-looking dispatch function with many branch targets to vary call-stack locations.

## Control Flow
`main()` allocates an aligned `MAXXX` byte array, then loops through offsets for char, short, int, and double access widths. For each offset it starts two identical worker threads through `steer()`, joins them, and calls `VALGRIND_HG_CLEAN_MEMORY` on the array to reset Helgrind shadow state before the next iteration.

## Dependencies
It depends on pthreads, assertions, malloc/free, stdio, `helgrind.h`, and Helgrind client request `VALGRIND_HG_CLEAN_MEMORY`.

## Integration Points
This test exercises Helgrind's shadow-memory cache, access-range painting, byte/word granularity, stack trace handling, and repeated cleanup of memory state.

## Risks
The file is intentionally huge because `steer()` enumerates many offset branches; editing it mechanically can change stack traces expected by regression output. The test assumes the allocated array is 8-byte aligned and asserts that condition.

## Test/Build Signals
Expected stderr contains repeated granularity/offset sections and race reports at the skipped unprotected offsets, with no spurious reports for mutex-protected writes after cleanup.
