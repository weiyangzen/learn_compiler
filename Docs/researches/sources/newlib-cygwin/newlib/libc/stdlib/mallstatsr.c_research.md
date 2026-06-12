# Research: sources/newlib-cygwin/newlib/libc/stdlib/mallstatsr.c

## Purpose

`mallstatsr.c` selects the reentrant malloc statistics printer from the shared allocator source.

## Important APIs/Data Structures

- The generated API is the `_malloc_stats_r`-style function selected by `DEFINE_MALLOC_STATS`.

## Control Flow

The file defines `DEFINE_MALLOC_STATS` and includes `_mallocr.c`; all runtime control flow lives in the selected statistics implementation.

## Dependencies

`_mallocr.c` supplies heap accounting and output behavior.

## Integration Points

Public diagnostics such as `malloc_stats()` can delegate to the function emitted here to print allocator state for the active reentrancy context.

## Risks

- Statistics output must remain consistent with allocator internals and `mallinfo` accounting.
- The selected implementation may write to standard streams, which can matter in embedded or reentrant contexts.

## Test/Build Signals

Build should emit the expected stats symbol once. Runtime checks should allocate/free blocks, call the stats routine, and verify it does not corrupt allocator state or recurse unsafely through stdio.
