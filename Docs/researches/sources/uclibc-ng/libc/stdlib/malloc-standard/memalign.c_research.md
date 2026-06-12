# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/memalign.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/memalign.c` implements aligned allocation for the standard allocator and provides aligned-allocation aliases where configured.

## Important APIs/Data Structures

Visible functions are `memalign; compile-time selectors are none; aliases/visibility entries are memalign`, `aligned_alloc`, `memalign`, `memalign`, `__libc_memalign. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important allocator structures include malloc_state`, `mchunkptr`, `bin lists`, `fastbins`, `top chunk`, `mmapped chunk headers`, `tunables`, `and recursive __malloc_lock` state.

## Control Flow

The function validates requested alignment, overallocates as needed, finds an aligned address inside the chunk, splits leading/trailing fragments, marks metadata consistently, and returns aligned user memory.

## Dependencies

Depends on `features.h`, `stddef.h`, `unistd.h`, `errno.h`, `string.h`, `malloc.h`, `dlmalloc-derived macros`, `system sbrk`/mmap hooks, errno, string helpers, and uClibc feature/locking macros.

## Integration Points

Integrates with the libc malloc ABI, `__libc_*` aliases, allocator statistics/tuning APIs, and every libc component that allocates memory.

## Risks

Invalid alignment, metadata around split chunks, aliases such as `aligned_alloc`, and freeing aligned allocations through normal `free` are the key risks.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
