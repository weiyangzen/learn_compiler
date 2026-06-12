# Research: sources/musl/src/malloc/replaced.c

## Purpose
This file defines weak allocator replacement hooks and flags used when malloc is interposed. It lets musl detect replaced allocation functions and route internal allocation choices appropriately.

## Important APIs/data structures
This file is primarily data: it contains about 0 numeric entries and no local C function definitions in the listed source.

## Control flow
The wrapper validates public API arguments and delegates to the selected allocator implementation. Error paths return NULL or errno-style codes consistently with the C/POSIX allocation contract. Key branches cover alignment validation.

## Dependencies
Includes: "dynlink.h".

## Integration points
Integration is at the public allocator ABI boundary and the internal libc allocation boundary. These files bridge standard malloc-family calls, errno conventions, and allocator replacement semantics.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass.
