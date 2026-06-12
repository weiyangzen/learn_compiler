# Research: sources/newlib-cygwin/libgloss/cr16/sbrk.c

## Purpose

`sbrk.c` implements the CR16 heap-extension hook used by newlib allocation routines. It manages a simple monotonic heap pointer within linker-defined heap bounds.

## Important APIs and Data Structures

- Exports `void *_sbrk(ptrdiff_t size)`.
- Uses linker symbols `_HEAP_START` and `_HEAP_MAX`.
- Maintains static state `heap_ptr` and `init_sbrk`.
- Sets `errno = ENOMEM` when allocation would exceed `_HEAP_MAX`.

## Control Flow

On the first call, `_sbrk` initializes `heap_ptr` to `_HEAP_START`. It saves the old heap pointer, checks whether `heap_ptr + size` would exceed `_HEAP_MAX`, fails with `(void *)-1` on overflow, otherwise advances `heap_ptr` by `size` and returns the previous pointer.

## Dependencies

The linker script must define `_HEAP_START` and `_HEAP_MAX`. The implementation depends on `<stddef.h>` for `ptrdiff_t`, `<errno.h>` for `ENOMEM`, and callers using `_sbrk` as a monotonic allocator backend.

## Integration Points

This file is archived into `libsim.a` and backs `malloc`, `calloc`, and other allocation routines. `_getenv.c` indirectly depends on it through `calloc`.

## Risks

There is no stack collision check, only a fixed linker-bound check. Negative `size` values can move the heap pointer backward without lower-bound validation. The static state is not thread-safe or interrupt-safe. Pointer arithmetic on `const char *` is used as the internal address model.

## Test and Build Signals

Signals include `malloc`/`calloc` succeeding within the linker heap range, allocations failing with `ENOMEM` past `_HEAP_MAX`, and link failures if the heap boundary symbols are absent from the CR16 linker script.
