# Research: sources/uclibc-ng/libc/stdlib/malloc/memalign.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/memalign.c` implements aligned allocation entry points for the compact malloc allocator.

## Important APIs and Data Structures

Important APIs include `memalign`, aliases such as `aligned_alloc`, and allocator helpers/macros from `malloc.h` and `heap.h`. Alignment and page-size relationships drive the data layout.

## Control Flow

The function validates alignment, allocates enough extra space to find an aligned user address, splits or frees leading/trailing portions back to the heap as needed, and records headers so `free` can reclaim the final block.

## Dependencies

Direct dependencies: `<errno.h>`, `<stdlib.h>`, `<unistd.h>`, `<sys/mman.h>`, `"malloc.h"`, `"heap.h"` It depends on malloc-family block metadata and system page information.

## Integration Points

It integrates with `posix_memalign`, `valloc`, `and callers requiring ABI- or hardware-aligned memory while still returning memory compatible with free`.

## Risks

Risks include accepting invalid non-power-of-two alignments, losing bytes during split/free, returning a pointer that `free` cannot map back to a block, and overflow in padded request sizes.

## Test and Build Signals

Signals are tests for multiple alignments, invalid alignments, large requests, `free` compatibility, and alias availability.
