# Research: sources/musl/src/malloc/mallocng/glue.h

## Purpose
This header adapts mallocng to musl libc internals. It provides lock, syscall, assertion, page-size, random-secret, and memory-mapping glue so the allocator core can stay mostly allocator-specific.

## Important APIs/data structures
Functions: get_random_secret, __malloc_atfork, rdlock, wrlock, unlock, upgradelock, resetlock, malloc_atfork. Tables/arrays: __malloc_lock. Macros/constants: MALLOC_GLUE_H, size_classes, ctx, alloc_meta, is_allzero, dump_heap, malloc, realloc.

## Control flow
Control flow is allocator-state driven: size requests map to classes, locks protect metadata transitions, slot masks select or activate groups, and large requests fall back to mmap-backed groups. Free/realloc-style paths recover metadata from user pointers before deciding whether to recycle, resize, or unmap storage. Key branches cover alignment validation, thread or process locking, mmap/brk memory mapping.

## Dependencies
Includes: <stdint.h>, <sys/mman.h>, <pthread.h>, <unistd.h>, <elf.h>, <string.h>, "atomic.h", "syscall.h", "libc.h", "lock.h", "dynlink.h", <assert.h>. Notable external calls/macros visible in the file include malloc, realloc, free, mmap, brk, memcpy.

## Integration points
Integration is with the mallocng allocator selected by musl build configuration. Public wrappers and internal __libc_* names rely on this metadata contract, so ABI-visible allocation functions, calloc zero-detection, and replacement hooks all meet here.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Mapping and heap-growth paths must handle failure atomically to avoid leaks, stale metadata, or returning overlapping storage. Lock ordering and atomic mask updates are concurrency-sensitive.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass. Mallocng-specific tests should cover slot reuse, mmap threshold behavior, metadata validation, and multithreaded allocation/free races.
