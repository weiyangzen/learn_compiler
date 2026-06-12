# Research: sources/musl/src/malloc/libc_calloc.c

## Purpose
This file provides the internal __libc_calloc symbol used inside libc. It exists so code that has allocator interposition disabled can still request zeroed allocations through a stable internal name.

## Important APIs/data structures
Macros/constants: calloc, malloc.

## Control flow
The wrapper validates public API arguments and delegates to the selected allocator implementation. Error paths return NULL or errno-style codes consistently with the C/POSIX allocation contract.

## Dependencies
Includes: "calloc.c". Notable external calls/macros visible in the file include malloc, calloc.

## Integration points
Integration is at the public allocator ABI boundary and the internal libc allocation boundary. These files bridge standard malloc-family calls, errno conventions, and allocator replacement semantics.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass.
