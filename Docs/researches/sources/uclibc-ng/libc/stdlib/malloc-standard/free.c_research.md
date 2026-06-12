# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/free.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/free.c` implements standard allocator deallocation, consolidation, trimming, and supporting state initialization paths.

## Important APIs/Data Structures

Visible functions are `__malloc_trim`, `malloc_trim`, `malloc_init_state`, `__malloc_consolidate`, `free; compile-time selectors are none; aliases/visibility entries are free`, `__libc_free. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important allocator structures include malloc_state`, `mchunkptr`, `bin lists`, `fastbins`, `top chunk`, `mmapped chunk headers`, `tunables`, `and recursive __malloc_lock` state.

## Control Flow

`free` maps user memory back to a chunk, handles mmapped chunks separately, locks the arena, places small chunks in fastbins or consolidates adjacent free chunks, updates bin links/top chunk, optionally trims memory, and unlocks.

## Dependencies

Depends on `malloc.h`, dlmalloc-derived macros, system `sbrk`/mmap hooks, errno, string helpers, and uClibc feature/locking macros.

## Integration Points

Integrates with the libc malloc ABI, `__libc_*` aliases, allocator statistics/tuning APIs, and every libc component that allocates memory.

## Risks

Double free, corrupted bin links, incorrect previous-in-use flags, missed trimming, and freeing aligned/mmapped chunks through the wrong path are critical hazards.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
