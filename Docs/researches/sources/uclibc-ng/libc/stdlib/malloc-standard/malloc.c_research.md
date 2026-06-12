# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/malloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/malloc.c` implements standard `malloc` allocation plus allocator-state initialization and optional consistency checks.

## Important APIs/Data Structures

Visible functions are `__do_check_chunk`, `__do_check_free_chunk`, `__do_check_inuse_chunk`, `__do_check_remalloced_chunk`, `__do_check_malloced_chunk`, `__do_check_malloc_state`, `__malloc_alloc`, `__malloc_largebin_index`, `malloc; compile-time selectors are none; aliases/visibility entries are malloc`, `__libc_malloc. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important allocator structures include malloc_state`, `mchunkptr`, `bin lists`, `fastbins`, `top chunk`, `mmapped chunk headers`, `tunables`, `and recursive __malloc_lock` state.

## Control Flow

The allocator normalizes the request size, locks the arena, serves small requests from fastbins or bins, splits larger chunks, extends the top chunk with morecore/mmap when needed, marks the returned chunk in-use, unlocks, and returns user memory.

## Dependencies

Depends on `malloc.h`, dlmalloc-derived macros, system `sbrk`/mmap hooks, errno, string helpers, and uClibc feature/locking macros.

## Integration Points

Integrates with the libc malloc ABI, `__libc_*` aliases, allocator statistics/tuning APIs, and every libc component that allocates memory.

## Risks

Chunk splitting/coalescing invariants, fastbin corruption, mmap threshold behavior, overflow in request sizing, and lock coverage are the main risks.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
