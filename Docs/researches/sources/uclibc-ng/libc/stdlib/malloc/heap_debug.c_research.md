# Research: sources/uclibc-ng/libc/stdlib/malloc/heap_debug.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/heap_debug.c` provides optional heap consistency and dump routines for the compact allocator.

## Important APIs and Data Structures

Important APIs are `__heap_dump_freelist`, `__heap_dump`, `__heap_check_failure`, `and __heap_check`, `guarded by HEAP_DEBUGGING`.

## Control Flow

When enabled, the routines walk free-list nodes, print ranges and sizes, and verify ordering, alignment, and non-overlap invariants. Failures report the calling context and abort or flag allocator corruption.

## Dependencies

Direct dependencies: `<stdlib.h>`, `<stdio.h>`, `<stdarg.h>`, `<string.h>`, `<unistd.h>`, `"malloc.h"`, `"heap.h"`

## Integration Points

It integrates with debug builds of `malloc`, `free`, `and related allocator files through MALLOC_DEBUGGING/HEAP_DEBUGGING` hooks.

## Risks

Risks are mostly diagnostic: stale invariants can produce false positives, while missing checks can hide allocator corruption until later crashes.

## Test and Build Signals

Signals are debug allocator builds and intentional corruption/unit tests that exercise heap check failure paths.
