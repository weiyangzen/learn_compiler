# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/free.c

## Purpose

`free.c` implements NVPTX `free` by undoing the local allocation header and calling CUDA's device `free`.

## Important APIs and Data Structures

The exported API is `void free(void *)`. It declares `sys_free(void *)` with assembler name `free`, while the user-visible wrapper is renamed by the compiler to avoid collision.

## Control Flow

If the input pointer is non-null, the function subtracts one `long long` slot to find the base pointer returned by `sys_malloc`, then passes that base to `sys_free`.

## Dependencies

It depends on `<stdlib.h>`, the header layout established by `malloc.c`, and CUDA-provided device `free`.

## Integration Points

This file pairs with `malloc.c` and `realloc.c` to provide libc heap operations on NVPTX.

## Risks

The pointer arithmetic assumes every freed pointer came from this wrapper and has exactly one stored-size header. Freeing foreign or interior pointers will pass an invalid base to CUDA free.

## Test and Build Signals

Build signals are symbol separation between wrapper `free` and CUDA `free`. Runtime tests should allocate, free null, free allocated blocks, and run under memory checking if available.
