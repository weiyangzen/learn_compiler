# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/malloc.c

## Purpose

`malloc.c` implements NVPTX `malloc` on top of CUDA's device allocator while storing allocation size metadata for `realloc`.

## Important APIs and Data Structures

The exported API is `void *malloc(size_t)`. It declares `sys_malloc(size_t)` with assembler name `malloc` and reserves a leading `long long` slot to store the requested size.

## Control Flow

The function requests `size + sizeof(long long)` bytes. On success it stores `size` in the header, advances the pointer past the header, and returns the user pointer.

## Dependencies

It depends on `<stdlib.h>`, CUDA-provided device `malloc`, and the compiler's symbol renaming convention for the user-visible wrapper.

## Integration Points

The allocation header is consumed by `free.c` and `realloc.c`, making this file the base of the NVPTX heap ABI inside newlib.

## Risks

The size addition is unchecked for overflow, and the header type/alignment must remain compatible with all returned user pointers. Changing the header format breaks `free` and `realloc`.

## Test and Build Signals

Build signals are no recursive call from wrapper `malloc` to itself. Runtime tests should check alignment, stored-size use through `realloc`, null on failure, and large-size overflow behavior.
