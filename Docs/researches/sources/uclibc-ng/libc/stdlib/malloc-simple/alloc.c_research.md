# Research: sources/uclibc-ng/libc/stdlib/malloc-simple/alloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc-simple/alloc.c` contains the simple allocator implementation shared by malloc, calloc, free, realloc, and memalign selector files.

## Important APIs/Data Structures

Visible functions are `calloc`, `free`, `__libc_free_aligned`, `memalign; compile-time selectors are MMAP_FLAGS`, `MMAP_FLAGS`, `__MALLOC_LOCK`, `__MALLOC_UNLOCK; aliases/visibility entries are memalign`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important allocator data includes allocation headers, requested size, alignment, mmap flags, and the global malloc lock when enabled.

## Control Flow

The allocator uses mmap/brk-style allocation metadata, optional locking, alignment headers, and direct release paths. Selector macros emit only the requested allocation API from the shared file.

## Dependencies

Depends on `features.h`, `unistd.h`, `stdio.h`, `stdlib.h`, `string.h`, `stdint.h`, `errno.h`, `sys/mman.h`, `malloc.h`, `bits/uClibc_mutex.h`, system memory interfaces, errno, string helpers for zeroing/copying, and uClibc malloc configuration macros.

## Integration Points

Integrates with the libc malloc ABI for configurations that choose the simple allocator instead of the standard allocator.

## Risks

Alignment bookkeeping, size overflow, mmap failure, zero-fill semantics, and free/realloc ownership checks are the main hazards.

## Test/Build Signals

Build the selected stdlib objects under the relevant uClibc feature options. Exercise libc tests for boundary values, errno, ABI aliases, locale or wchar variants, and configured allocator or PTY behavior.
