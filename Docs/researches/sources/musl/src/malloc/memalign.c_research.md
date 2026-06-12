# Research: sources/musl/src/malloc/memalign.c

## Purpose
This file implements obsolete memalign-compatible aligned allocation by forwarding to the allocator aligned allocation backend. It preserves the historical API while sharing validation and placement behavior with the main aligned allocation implementation.

## Important APIs/data structures
Macros/constants: _BSD_SOURCE.

## Control flow
The wrapper validates public API arguments and delegates to the selected allocator implementation. Error paths return NULL or errno-style codes consistently with the C/POSIX allocation contract. Key branches cover alignment validation.

## Dependencies
Includes: <stdlib.h>.

## Integration points
Integration is at the public allocator ABI boundary and the internal libc allocation boundary. These files bridge standard malloc-family calls, errno conventions, and allocator replacement semantics.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass.
