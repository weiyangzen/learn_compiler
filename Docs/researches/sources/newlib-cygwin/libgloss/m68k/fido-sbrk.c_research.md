# Research: sources/newlib-cygwin/libgloss/m68k/fido-sbrk.c

## Purpose

Implements simple Fido heap growth bounded by linker-provided heap end.

## Important APIs and Data Structures

Exports `sbrk(ptrdiff_t)`. Uses linker symbols `_end` and `_heapend` and a static `curbrk` pointer.

## Control Flow

It returns the current break, rejects requests that pass `_heapend` with `(void *)-1`, otherwise advances `curbrk` by the requested increment.

## Dependencies

Depends on Fido linker scripts defining `_end` and `_heapend` consistently with available RAM.

## Integration Points

Used by newlib allocation when linked with `libfido.a`.

## Risks

It does not set `errno`, reject negative shrinkage explicitly, or provide locking. Heap bounds are only as accurate as the linker script.

## Test and Build Signals

Signals include malloc succeeding within `_heapend` and failing once the break would cross the configured heap boundary.
