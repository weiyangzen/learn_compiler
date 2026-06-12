# Research: sources/uclibc-ng/libc/stdlib/malloc/realloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/realloc.c` implements `realloc` for the compact heap allocator.

## Important APIs and Data Structures

Important APIs and structures are `realloc`, `malloc`, `free`, `memcpy`, `MALLOC_BASE`, `MALLOC_SIZE`, `MALLOC_SET_SIZE`, `__heap_alloc_at`, `and __heap_free`.

## Control Flow

The function delegates null input to `malloc`, frees on zero size, normalizes the request with header and heap alignment, tries to grow in place by allocating immediately after the block, falls back to allocate-copy-free, or shrinks by returning tail space to the heap when the remainder is large enough.

## Dependencies

Direct dependencies: `<stdlib.h>`, `<string.h>`, `<errno.h>`, `"malloc.h"`, `"heap.h" It depends on heap lock helpers and block header macros shared with malloc and free`.

## Integration Points

It integrates tightly with the compact heap free-list allocator and must preserve block metadata used by all malloc-family entry points.

## Risks

Risks include copying the wrong size, failing to preserve old memory on allocation failure, off-by-header errors, and fragmentation if shrink thresholds are wrong.

## Test and Build Signals

Signals are realloc tests for null, zero, grow-in-place, grow-copy, shrink, OOM preservation, and heap debug validation.
