# Research: sources/newlib-cygwin/newlib/libc/machine/xstormy16/mstats.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xstormy16/mstats.c` builds the Xstormy16 `mstats` allocator entry point by selecting the matching `tiny-malloc.c` feature macro or reentrant wrapper.

## Important APIs and Data Structures

- Primary public symbols or entry points: `mallinfo`, `malloc_stats`, `mallopt`.
- Assembly or exported labels detected: `TODO`.
- Important macros: `DEFINE_MALLINFO`, `DEFINE_MALLOC_STATS`, `DEFINE_MALLOPT`.
- Direct includes: `tiny-malloc.c`.
- Allocator state is centered on `struct freelist_entry`, global `__malloc_end`, and global `__malloc_freelist` when `tiny-malloc.c` bodies are enabled.

## Control Flow

The file defines a `DEFINE_*` selector and includes `tiny-malloc.c`, so preprocessing emits only the allocator body needed for this public entry point.

## Dependencies

The file depends on direct includes `tiny-malloc.c`; newlib malloc/reentrancy declarations and Xstormy16 stack-pointer/heap-direction assumptions.

## Integration Points

This file contributes to the Xstormy16 allocator and runtime support selected by its machine `Makefile.inc`.

## Risks

The allocator is intentionally not thread-safe and assumes the heap/stack gap model remains valid; fragmentation and downward-growing heap handling are key risks.

## Test and Build Signals

Source size signal: 6 lines. allocator tests should exercise allocation, free/coalescing, realloc growth/shrink, calloc zeroing, alignment, valloc, and exhaustion near the stack gap.
