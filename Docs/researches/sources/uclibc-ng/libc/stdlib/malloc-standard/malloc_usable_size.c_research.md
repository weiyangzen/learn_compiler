# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/malloc_usable_size.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/malloc_usable_size.c` implements an auxiliary standard-allocator API for statistics, tuning, or size introspection.

## Important APIs/Data Structures

Visible functions are `malloc_usable_size; compile-time selectors are OVERHEAD`, `CHUNK_SIZE`, `MEM_TO_CHUNK; aliases/visibility entries are none. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important allocator structures include malloc_state`, `mchunkptr`, `bin lists`, `fastbins`, `top chunk`, `mmapped chunk headers`, `tunables`, `and recursive __malloc_lock` state.

## Control Flow

The function locks or reads allocator state, computes the requested statistic/tuning/usable-size result from chunk or arena metadata, updates tunables when allowed, and returns the public malloc API result.

## Dependencies

Depends on `malloc.h`, dlmalloc-derived macros, system `sbrk`/mmap hooks, errno, string helpers, and uClibc feature/locking macros.

## Integration Points

Integrates with the libc malloc ABI, `__libc_*` aliases, allocator statistics/tuning APIs, and every libc component that allocates memory.

## Risks

Stale arena state, unsupported tunables, chunk-header assumptions, and ABI compatibility with historical malloc APIs are the main risks.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
