# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/calloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/calloc.c` implements zero-initializing allocation for the standard allocator.

## Important APIs/Data Structures

Visible functions are `calloc; compile-time selectors are none; aliases/visibility entries are calloc`, `__libc_calloc. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important allocator structures include malloc_state`, `mchunkptr`, `bin lists`, `fastbins`, `top chunk`, `mmapped chunk headers`, `tunables`, `and recursive __malloc_lock` state.

## Control Flow

The function checks multiplication overflow, calls malloc/internal allocation, zeroes the usable byte range when needed, and returns NULL on overflow or allocation failure.

## Dependencies

Depends on `malloc.h`, dlmalloc-derived macros, system `sbrk`/mmap hooks, errno, string helpers, and uClibc feature/locking macros.

## Integration Points

Integrates with the libc malloc ABI, `__libc_*` aliases, allocator statistics/tuning APIs, and every libc component that allocates memory.

## Risks

Size multiplication overflow and assumptions about freshly mapped zero pages can lead to underallocation or missed initialization.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
