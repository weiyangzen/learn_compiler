# Research: sources/musl/src/malloc/mallocng/donate.c

## Purpose
This file is part of musl mallocng and implements the donate operation. It works with meta/group slot metadata, guarded mmap/brk backing storage, and allocator locking to provide the modern allocator behavior.

## Important APIs/data structures
Functions: donate, __malloc_donate. Data structures referenced or defined: struct meta.

## Control flow
Control flow is allocator-state driven: size requests map to classes, locks protect metadata transitions, slot masks select or activate groups, and large requests fall back to mmap-backed groups. Free/realloc-style paths recover metadata from user pointers before deciding whether to recycle, resize, or unmap storage.

## Dependencies
Includes: <stdlib.h>, <stdint.h>, <limits.h>, <string.h>, <sys/mman.h>, <errno.h>, "meta.h".

## Integration points
Integration is with the mallocng allocator selected by musl build configuration. Public wrappers and internal __libc_* names rely on this metadata contract, so ABI-visible allocation functions, calloc zero-detection, and replacement hooks all meet here.

## Risks
Allocator metadata invariants are security- and correctness-critical; slot masks, chunk sizes, and alignment headers must stay synchronized across malloc/free/realloc paths. Errno values are part of the observable API behavior.

## Test/build signals
Build signals: compile in the selected allocator configuration without duplicate public malloc-family symbols. Test signals: allocation/free/realloc stress tests, alignment checks, overflow checks, calloc zeroing checks, and sanitizer-style heap corruption probes should pass. Mallocng-specific tests should cover slot reuse, mmap threshold behavior, metadata validation, and multithreaded allocation/free races.
