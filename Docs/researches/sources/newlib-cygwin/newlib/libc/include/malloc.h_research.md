# Research: sources/newlib-cygwin/newlib/libc/include/malloc.h

## Purpose
This public allocator header declares Newlib malloc-family APIs, reentrant allocator variants, mallinfo statistics, and mallopt tuning constants.

## Important APIs/data structures
It declares `malloc`, `free`, `realloc`, `calloc`, `memalign`, `valloc`, `pvalloc`, `malloc_trim`, `malloc_usable_size`, `mallinfo`, `malloc_stats`, `mallopt`, `mstats`, and reentrant `_malloc_r`-style variants using `struct _reent *`. `struct mallinfo` reports arena, block, and free-space accounting. Constants include `M_TRIM_THRESHOLD`, `M_TOP_PAD`, `M_MMAP_THRESHOLD`, and `M_MMAP_MAX`.

## Control flow
Feature visibility controls optional declarations such as `valloc`, `pvalloc`, `malloc_trim`, `malloc_usable_size`, and `cfree`. The header wraps declarations in C linkage and includes machine malloc customizations.

## Dependencies
It includes `<_ansi.h>`, `<sys/reent.h>`, `<stddef.h>`, and `<machine/malloc.h>`.

## Integration points
`stdlib.h` overlaps with the core allocation API, while this header exposes allocator-specific diagnostics and tuning. Reentrant variants integrate with Newlib's `_reent` state model.

## Risks
Allocator declarations are ABI-sensitive and must match implementation attributes and visibility. `struct mallinfo` uses `int` fields, which can overflow on large heaps.

## Test/build signals
Allocator smoke tests should compile both `<stdlib.h>` and `<malloc.h>`, exercise reentrant and non-reentrant functions, and verify feature-gated symbols link only when expected.
