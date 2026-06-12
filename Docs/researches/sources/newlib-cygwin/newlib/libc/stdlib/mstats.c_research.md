# Research: sources/newlib-cygwin/newlib/libc/stdlib/mstats.c

## Purpose

`mstats.c` provides public malloc statistics, tuning, and compatibility wrappers, including fallback stubs when full malloc support is not present.

## Important APIs/Data Structures

- `mallinfo()` returns `struct mallinfo` heap accounting.
- `malloc_stats()` prints allocator statistics.
- `mallopt(int parameter_number, int parameter_value)` tunes allocator behavior.
- `_mstats_r(struct _reent *ptr, char *s)` and `mstats(char *s)` provide legacy statistics output.

## Control Flow

In the normal allocator build, wrappers delegate to reentrant allocator functions such as `_mallinfo_r`, `_malloc_stats_r`, and `_mallopt_r`. When malloc is externally provided, fallback stubs return empty/default values or no-op behavior so code can still link.

## Dependencies

`_ansi.h`, `reent.h`, `stdlib.h`, `malloc.h`, and `stdio.h` provide declarations, reentrancy, allocator structs, and output routines.

## Integration Points

Diagnostics and tuning tools use these functions to inspect or adjust the same heap managed by `malloc`. The file bridges public legacy names to the reentrant allocator implementation.

## Risks

- Statistics can become inconsistent if allocator metadata changes without matching accounting updates.
- Printing stats may interact with stdio allocation or locks.
- Fallback behavior under `MALLOC_PROVIDED` may hide missing allocator diagnostics.

## Test/Build Signals

Tests should allocate/free known patterns and verify `mallinfo` trends, call `malloc_stats()` without heap corruption, exercise supported/unsupported `mallopt` parameters, and build with `MALLOC_PROVIDED`.
