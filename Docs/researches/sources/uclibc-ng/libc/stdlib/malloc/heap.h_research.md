# Research: sources/uclibc-ng/libc/stdlib/malloc/heap.h

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/heap.h` declares the free-list heap substrate used by the compact malloc implementation.

## Important APIs and Data Structures

Important data structures are `struct heap_free_area`, `heap pointer lists`, `optional mutex macros`, `granularity and size-adjustment macros`, `HEAP_INIT_WITH_FA`, `HEAP_DECLARE_STATIC_FREE_AREA`, `and hidden APIs such as __heap_alloc`, `__heap_alloc_at`, `__heap_free`, and debug check/dump hooks.

## Control Flow

This header has no runtime flow by itself. At compile time it configures locking, alignment, free-area boundaries, static heap initialization, and prototypes used by the heap allocation/free implementation files.

## Dependencies

Direct dependencies: `<features.h>`, `<bits/uClibc_mutex.h>` It depends on uClibc feature and mutex definitions.

## Integration Points

It is the shared contract between `malloc.c`, `free.c`, `realloc.c`, `memalign.c`, and the heap operation implementation files.

## Risks

Risks include ABI-invisible but allocator-critical structure layout changes, granularity mismatches, and lock macro changes that make heap operations unsafe under threads.

## Test and Build Signals

Signals are successful malloc-family builds under threaded and non-threaded configurations, plus heap debug validation for free-list order and coalescing.
