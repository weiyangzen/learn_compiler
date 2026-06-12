# Research: sources/musl/src/malloc/oldmalloc/malloc_usable_size.c

## Purpose
This file is part of musl oldmalloc and implements the malloc_usable_size operation over chunk headers and size-class bins. It supports legacy allocator builds where bin maps, chunk coalescing, and brk/mmap expansion drive allocation behavior.

## Important APIs/data structures
Functions: malloc_usable_size.

## Control flow
Control flow follows the legacy chunk allocator: sizes are rounded, bins are selected from bin maps, chunks are split or merged under locks, and heap growth uses brk or mmap depending on size and safety checks.

## Dependencies
Includes: <malloc.h>, "malloc_impl.h". Notable external calls/macros visible in the file include malloc, realloc.

## Integration points
Integration is with the legacy allocator variant selected at build time. The chunk/bin structures are shared across oldmalloc malloc, free, realloc, aligned allocation, and usable-size entry points.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass. Oldmalloc-specific tests should cover bin splitting/coalescing, brk versus mmap growth, and usable-size reporting.
