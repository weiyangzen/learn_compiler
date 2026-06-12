# Research: sources/uclibc-ng/libc/stdlib/malloc-standard/malloc.h

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-standard/malloc.h` defines the dlmalloc-derived standard allocator internals used by the malloc-standard implementation files.

## Important APIs/Data Structures

Visible functions are `none; compile-time selectors are __MALLOC_LOCK`, `__MALLOC_UNLOCK`, `MALLOC_ALIGNMENT`, `MALLOC_ALIGN_MASK`, `TRIM_FASTBINS`, `MORECORE`, `MORECORE_FAILURE`, `MORECORE_CONTIGUOUS`, `MMAP_AS_MORECORE_SIZE`, `malloc_getpagesize`, `malloc_getpagesize`, `M_MXFAST`, `DEFAULT_MXFAST`, `M_TRIM_THRESHOLD`, `DEFAULT_TRIM_THRESHOLD`, `M_TOP_PAD`, `DEFAULT_TOP_PAD`, `M_MMAP_THRESHOLD; aliases/visibility entries are none. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important allocator structures include malloc_state`, `mchunkptr`, `bin lists`, `fastbins`, `top chunk`, `mmapped chunk headers`, `tunables`, `and recursive __malloc_lock` state.

## Control Flow

There is no standalone runtime flow; the header supplies chunk layout, bin macros, arena state accessors, locking macros, morecore/mmap hooks, and tuning constants consumed by allocator C files.

## Dependencies

Depends on `features.h`, `stddef.h`, `unistd.h`, `errno.h`, `string.h`, `malloc.h`, `stdlib.h`, `sys/mman.h`, `bits/uClibc_mutex.h`, `bits/uClibc_page.h`, `unistd.h`, `fcntl.h`, `sys/mman.h`, `assert.h`, `dlmalloc-derived macros`, `system sbrk`/mmap hooks, errno, string helpers, and uClibc feature/locking macros.

## Integration Points

Integrates with the libc malloc ABI, `__libc_*` aliases, allocator statistics/tuning APIs, and every libc component that allocates memory.

## Risks

Changing chunk flags, alignment, bin indexes, or lock macros can corrupt every allocator operation and break ABI assumptions such as `malloc_usable_size`.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
