# Research: sources/newlib-cygwin/newlib/libc/machine/xstormy16/reallocr.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xstormy16/reallocr.c` builds the Xstormy16 `reallocr` allocator entry point by selecting the matching `tiny-malloc.c` feature macro or reentrant wrapper.

## Important APIs and Data Structures

- Primary public symbols or entry points: `_realloc_r`.
- Direct includes: `malloc.h`.
- Allocator state is centered on `struct freelist_entry`, global `__malloc_end`, and global `__malloc_freelist` when `tiny-malloc.c` bodies are enabled.

## Control Flow

The reentrant wrapper ignores the `_reent` argument and delegates directly to the corresponding non-reentrant allocator primitive supplied by `tiny-malloc.c`.

## Dependencies

The file depends on direct includes `malloc.h`; newlib malloc/reentrancy declarations and Xstormy16 stack-pointer/heap-direction assumptions.

## Integration Points

This file contributes to the Xstormy16 allocator and runtime support selected by its machine `Makefile.inc`.

## Risks

The allocator is intentionally not thread-safe and assumes the heap/stack gap model remains valid; fragmentation and downward-growing heap handling are key risks.

## Test and Build Signals

Source size signal: 7 lines. allocator tests should exercise allocation, free/coalescing, realloc growth/shrink, calloc zeroing, alignment, valloc, and exhaustion near the stack gap.
