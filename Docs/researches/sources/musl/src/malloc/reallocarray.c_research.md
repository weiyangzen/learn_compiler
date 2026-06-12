# Research: sources/musl/src/malloc/reallocarray.c

## Purpose
This file implements reallocarray, adding checked nmemb*size multiplication before delegating to realloc. Its role is overflow-safe resizing for array allocations.

## Important APIs/data structures
Macros/constants: _BSD_SOURCE.

## Control flow
The wrapper validates public API arguments and delegates to the selected allocator implementation. Error paths return NULL or errno-style codes consistently with the C/POSIX allocation contract. Key branches cover overflow/underflow paths.

## Dependencies
Includes: <errno.h>, <stdlib.h>. Notable external calls/macros visible in the file include realloc.

## Integration points
Integration is at the public allocator ABI boundary and the internal libc allocation boundary. These files bridge standard malloc-family calls, errno conventions, and allocator replacement semantics.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass.
