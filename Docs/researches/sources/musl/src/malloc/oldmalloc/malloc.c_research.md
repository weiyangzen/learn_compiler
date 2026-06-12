# Research: sources/musl/src/malloc/oldmalloc/malloc.c

## Purpose
This file is part of musl oldmalloc and implements the malloc operation over chunk headers and size-class bins. It supports legacy allocator builds where bin maps, chunk coalescing, and brk/mmap expansion drive allocation behavior.

## Important APIs/data structures
Functions: lock, unlock, lock_bin, unlock_bin, first_set, bin_index, bin_index_up, __dump_heap, traverses_stack_p, adjust_size, and related static helpers. Tables/arrays: split_merge_lock, debruijn64, debruijn32, bin_tab. Macros/constants: _GNU_SOURCE, malloc, realloc, free, inline. Data structures referenced or defined: struct bin, struct chunk.

## Control flow
Control flow follows the legacy chunk allocator: sizes are rounded, bins are selected from bin maps, chunks are split or merged under locks, and heap growth uses brk or mmap depending on size and safety checks. Key branches cover overflow/underflow paths, alignment validation, thread or process locking, mmap/brk memory mapping.

## Dependencies
Includes: <stdlib.h>, <string.h>, <limits.h>, <stdint.h>, <errno.h>, <sys/mman.h>, "libc.h", "atomic.h", "pthread_impl.h", "malloc_impl.h", "fork_impl.h". Notable external calls/macros visible in the file include malloc, realloc, free, mmap, brk, memcpy.

## Integration points
Integration is with the legacy allocator variant selected at build time. The chunk/bin structures are shared across oldmalloc malloc, free, realloc, aligned allocation, and usable-size entry points.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Mapping and heap-growth paths must handle failure atomically to avoid leaks, stale metadata, or returning overlapping storage. Lock ordering and atomic mask updates are concurrency-sensitive. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass. Oldmalloc-specific tests should cover bin splitting/coalescing, brk versus mmap growth, and usable-size reporting.
