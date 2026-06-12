# Research: sources/newlib-cygwin/newlib/libc/stdlib/msize.c

## Purpose

`msize.c` provides the public `malloc_usable_size()` wrapper for querying the usable size of an allocated heap block.

## Important APIs/Data Structures

- `malloc_usable_size(void *aptr)` returns the allocator-reported usable byte count.

## Control Flow

The wrapper forwards directly to `_malloc_usable_size_r(_REENT, aptr)` when global allocator APIs are enabled.

## Dependencies

`_ansi.h`, `reent.h`, `stdlib.h`, and `malloc.h` provide declarations and the reentrant allocator query.

## Integration Points

The function exposes allocator internals to callers that want to know the actual chunk payload size. It relies on the same chunk metadata as malloc/free.

## Risks

- The pointer must refer to a valid allocation; invalid pointers can expose allocator metadata corruption.
- The result may exceed the originally requested size and is not portable across allocators.

## Test/Build Signals

Tests should query allocated blocks of several sizes, zero-size allocations if supported, freed/invalid pointer diagnostics under debug builds, and `_REENT_ONLY`/external malloc configurations.
