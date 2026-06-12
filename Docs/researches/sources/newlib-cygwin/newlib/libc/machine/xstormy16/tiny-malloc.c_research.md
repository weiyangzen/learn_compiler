# Research: sources/newlib-cygwin/newlib/libc/machine/xstormy16/tiny-malloc.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xstormy16/tiny-malloc.c` contains the configurable small-footprint allocator used by the Xstormy16 malloc-family wrapper files.

## Important APIs and Data Structures

- Primary public symbols or entry points: `malloc`, `free`, `realloc`, `memalign`, `calloc`.
- Assembly or exported labels detected: `done`.
- Important macros: `CAN_ALLOC_P`, `MALLOC_DIRECTION`, `MALLOC_LIMIT`, `MALLOC_MINIMUM_GAP`, `M_ALIGN`, `M_ALIGN_SUB`, `REALLOC_ZERO_BYTES_FREES`, `REAL_SIZE`.
- Direct includes: `malloc.h`, `stddef.h`, `stdio.h`, `string.h`.
- Allocator state is centered on `struct freelist_entry`, global `__malloc_end`, and global `__malloc_freelist` when `tiny-malloc.c` bodies are enabled.

## Control Flow

Feature macros select individual allocator bodies. Allocation first scans the freelist, splits or extends the final free block when possible, otherwise moves `__malloc_end` while checking the stack gap. Freeing reinserts blocks in address order and coalesces neighbors; higher-level APIs layer realloc, calloc, memalign, valloc, usable-size, stats, and mallinfo behavior on that core.

## Dependencies

The file depends on direct includes `malloc.h`, `stddef.h`, `stdio.h`, `string.h`; newlib malloc/reentrancy declarations and Xstormy16 stack-pointer/heap-direction assumptions.

## Integration Points

This file contributes to the Xstormy16 allocator and runtime support selected by its machine `Makefile.inc`.

## Risks

The allocator is intentionally not thread-safe and assumes the heap/stack gap model remains valid; fragmentation and downward-growing heap handling are key risks.

## Test and Build Signals

Source size signal: 603 lines. allocator tests should exercise allocation, free/coalescing, realloc growth/shrink, calloc zeroing, alignment, valloc, and exhaustion near the stack gap.
