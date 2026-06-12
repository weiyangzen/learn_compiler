# Research: sources/musl/src/malloc/mallocng/meta.h

## Purpose
This header defines the mallocng allocator metadata model. It describes groups, slots, meta areas, the global allocator context, and inline helpers for queueing metadata, deriving allocation headers, validating slots, and framing user pointers.

## Important APIs/data structures
Functions: queue, dequeue, free_meta, activate_group, get_slot_index, get_nominal_size, get_stride, set_size, size_to_class, size_overflows, and related static helpers. Tables/arrays: size_classes, pad, storage, unmap_seq. Macros/constants: MALLOC_META_H, MMAP_THRESHOLD, UNIT, IB, PGSZ, PGSZ. Data structures referenced or defined: struct group, struct meta, struct meta_area, struct malloc_context.

## Control flow
Control flow is allocator-state driven: size requests map to classes, locks protect metadata transitions, slot masks select or activate groups, and large requests fall back to mmap-backed groups. Free/realloc-style paths recover metadata from user pointers before deciding whether to recycle, resize, or unmap storage. Key branches cover overflow/underflow paths, thread or process locking, mmap/brk memory mapping.

## Dependencies
Includes: <stdint.h>, <errno.h>, <limits.h>, "glue.h". Notable external calls/macros visible in the file include free, brk.

## Integration points
Integration is with the mallocng allocator selected by musl build configuration. Public wrappers and internal __libc_* names rely on this metadata contract, so ABI-visible allocation functions, calloc zero-detection, and replacement hooks all meet here.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Mapping and heap-growth paths must handle failure atomically to avoid leaks, stale metadata, or returning overlapping storage. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass. Mallocng-specific tests should cover slot reuse, mmap threshold behavior, metadata validation, and multithreaded allocation/free races.
