# Research: sources/uclibc-ng/include/malloc.h

## Purpose
Exposes uClibc-ng allocation APIs, optional malloc tuning/statistics interfaces, and internal allocation-failure hooks.

## Important APIs/Data Structures
Declares `malloc`, `calloc`, `realloc`, `free`, `memalign`, `optional valloc`, `struct mallinfo`, `mallinfo()`, `malloc_trim()`, `malloc_stats()`, `malloc_usable_size()`, `mallopt()`, `and tuning constants such as M_TRIM_THRESHOLD. Internal APIs include __uc_malloc() and __uc_malloc_failed`.

## Control Flow
The header adapts prototypes for ANSI C, C++, GCC `throw()`, `and feature macros such as __MALLOC_STANDARD__`, `__USE_SVID`, `__USE_GNU`, `and __UCLIBC_SUSV2_LEGACY__`.

## Dependencies
Depends on `<features.h>`, `<stddef.h> or fallback typedefs`, `and <stdio.h> for malloc_stats()`.

## Integration Points
Used by public applications and internal libc paths needing fail-hard allocation.

## Risks
Allocation attributes and C++ exception specifications affect optimization and linkage. `__uc_malloc_failed` handlers must not use stdio and can create reentrancy hazards.

## Test/Build Signals
Signals include compile tests for standard allocation prototypes, feature-gated mallinfo/mallopt visibility, and runtime allocation/free smoke tests.
