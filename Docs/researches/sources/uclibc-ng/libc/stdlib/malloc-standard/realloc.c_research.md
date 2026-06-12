# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/realloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/realloc.c` provides the dlmalloc-derived `realloc` implementation used by the malloc-standard allocator.

## Important APIs and Data Structures

Important APIs and structures include `realloc`, `mstate`, `mchunkptr`, `chunk headers`, `av->top`, `mmap chunk state`, `and allocator macros such as mem2chunk`, `chunksize`, `unlink`, `and checked_request2size`.

## Control Flow

The function handles `NULL` and zero-size special cases, normalizes the requested size, locks the allocator, and then either shrinks in place, expands into the top chunk, absorbs a following free chunk, allocates and copies, or handles mmap-backed chunks with `mremap`/copy fallback.

## Dependencies

Direct dependencies: `"malloc.h"` It relies on dlmalloc state and macros declared by the allocator's `malloc.h`.

## Integration Points

It integrates with malloc-standard's `malloc`, `free`, `chunk validation`, `mmap accounting`, `and libc's public realloc/__libc_realloc` aliases.

## Risks

Risks concentrate around chunk metadata corruption, incorrect copy sizes, mmap remap accounting, lock/unlock balance, and compatibility for `realloc(ptr, 0)` semantics.

## Test and Build Signals

Signals are allocator build success, stress tests for shrink/grow/copy/mmap paths, and heap consistency checks around adjacent free chunks and top-chunk growth.
