# Research: sources/newlib-cygwin/libgloss/visium/sbrk.c

## Purpose

`sbrk.c` implements Visium heap growth between linker-defined heap bounds.

## Important APIs/Data Structures

- Entry point: `sbrk(ptrdiff_t nbytes)`.
- Linker symbols: `_sheap` and `_eheap`.
- Static heap pointer starts at `_sheap`.
- Successful allocations are zero-filled with `memset`; failures set `errno = ENOMEM`.

## Control Flow

For nonnegative requests that fit before `_eheap`, the function returns the current heap pointer, advances it, clears the allocated region, and returns. Otherwise it fails.

## Dependencies

It depends on linker script heap symbols plus `<unistd.h>`, `<errno.h>`, and `<string.h>`.

## Integration Points

Newlib allocation uses this function in Visium serial and hosted libraries.

## Risks

Negative `nbytes` is not supported as heap shrink. The boundary test uses `< _eheap`, leaving no allocation that lands exactly on `_eheap`.

## Test/Build Signals

Allocation tests should verify zero-filled memory, monotonic growth, and `ENOMEM` at the heap limit.
