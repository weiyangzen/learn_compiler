# Research: sources/musl/src/malloc/calloc.c

## Purpose
This file implements the public calloc path. It checks multiplication overflow, obtains memory through malloc, and avoids unnecessary clearing when allocator metadata can prove the allocation is already zero-filled.

## Important APIs/data structures
Functions: mal0_clear, allzerop. Data structures referenced or defined: typedef T.

## Control flow
The wrapper validates public API arguments and delegates to the selected allocator implementation. Error paths return NULL or errno-style codes consistently with the C/POSIX allocation contract. Key branches cover overflow/underflow paths, weak aliases.

## Dependencies
Includes: <stdlib.h>, <stdint.h>, <string.h>, <errno.h>, "dynlink.h". Notable external calls/macros visible in the file include malloc, calloc.

## Integration points
Integration is at the public allocator ABI boundary and the internal libc allocation boundary. These files bridge standard malloc-family calls, errno conventions, and allocator replacement semantics. Weak aliases present: allzerop, __malloc_allzerop.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass.
