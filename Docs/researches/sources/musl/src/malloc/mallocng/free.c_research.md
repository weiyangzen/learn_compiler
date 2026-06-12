# Research: sources/musl/src/malloc/mallocng/free.c

## Purpose
This file supplies the public free wrapper for the selected allocator build. It forwards to the libc allocator implementation while preserving the exported ABI boundary.

## Important APIs/data structures
Functions: free_group, okay_to_free, nontrivial_free, free. Macros/constants: _BSD_SOURCE. Data structures referenced or defined: struct mapinfo, struct meta.

## Control flow
Control flow is allocator-state driven: size requests map to classes, locks protect metadata transitions, slot masks select or activate groups, and large requests fall back to mmap-backed groups. Free/realloc-style paths recover metadata from user pointers before deciding whether to recycle, resize, or unmap storage. Key branches cover thread or process locking, mmap/brk memory mapping.

## Dependencies
Includes: <stdlib.h>, <sys/mman.h>, "meta.h". Notable external calls/macros visible in the file include free, munmap.

## Integration points
Integration is with the mallocng allocator selected by musl build configuration. Public wrappers and internal __libc_* names rely on this metadata contract, so ABI-visible allocation functions, calloc zero-detection, and replacement hooks all meet here.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Mapping and heap-growth paths must handle failure atomically to avoid leaks, stale metadata, or returning overlapping storage. Lock ordering and atomic mask updates are concurrency-sensitive. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass. Mallocng-specific tests should cover slot reuse, mmap threshold behavior, metadata validation, and multithreaded allocation/free races.
