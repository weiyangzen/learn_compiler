# Research: sources/musl/src/malloc/oldmalloc/malloc_impl.h

## Purpose
This header defines the legacy allocator chunk/bin representation and helper macros. It is the shared contract between oldmalloc allocation, free, aligned allocation, and usable-size code.

## Important APIs/data structures
Tables/arrays: lock. Macros/constants: MALLOC_IMPL_H, SIZE_ALIGN, SIZE_MASK, OVERHEAD, MMAP_THRESHOLD, DONTCARE, RECLAIM, CHUNK_SIZE(c). Data structures referenced or defined: struct chunk, struct bin.

## Control flow
There is no runtime control flow in this header; consumers include it to obtain declarations, macros, structures, or static table initializers. Build-time inclusion order and exact table shape are therefore the meaningful flow constraints. Key branches cover alignment validation, thread or process locking, mmap/brk memory mapping.

## Dependencies
Includes: <sys/mman.h>, "dynlink.h".

## Integration points
Integration is with the legacy allocator variant selected at build time. The chunk/bin structures are shared across oldmalloc malloc, free, realloc, aligned allocation, and usable-size entry points.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Lock ordering and atomic mask updates are concurrency-sensitive.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass. Oldmalloc-specific tests should cover bin splitting/coalescing, brk versus mmap growth, and usable-size reporting.
