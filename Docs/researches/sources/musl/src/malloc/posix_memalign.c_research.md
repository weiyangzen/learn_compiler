# Research: sources/musl/src/malloc/posix_memalign.c

## Purpose
This file implements posix_memalign with POSIX argument validation. It verifies pointer alignment constraints, delegates allocation to aligned_alloc, and returns errno-style status codes rather than setting only errno.

## Important APIs/data structures
Functions: posix_memalign.

## Control flow
The wrapper validates public API arguments and delegates to the selected allocator implementation. Error paths return NULL or errno-style codes consistently with the C/POSIX allocation contract. Key branches cover alignment validation.

## Dependencies
Includes: <stdlib.h>, <errno.h>.

## Integration points
Integration is at the public allocator ABI boundary and the internal libc allocation boundary. These files bridge standard malloc-family calls, errno conventions, and allocator replacement semantics.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass.
