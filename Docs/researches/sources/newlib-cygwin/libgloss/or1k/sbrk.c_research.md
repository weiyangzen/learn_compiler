# Research: sources/newlib-cygwin/libgloss/or1k/sbrk.c

## Purpose
Implements OR1K reentrant heap growth for newlib allocation.

## Important APIs/Data Structures
Exports `_sbrk_r(struct _reent *reent, ptrdiff_t incr)`. Defines `_or1k_heap_start` initialized from linker symbol `end` and `_or1k_heap_end`.

## Control Flow
The function disables interrupt and timer exceptions, initializes `_or1k_heap_end` once with compare-and-swap, loops using `or1k_sync_cas` to atomically advance the heap by `incr`, restores timer/interrupt state, and returns the previous heap end.

## Dependencies
Depends on `<reent.h>`, `or1k-support.h`, linker symbol `end`, interrupt/timer control, and synchronization primitives.

## Integration Points
Used by newlib malloc and by OR1K runtime initialization to allocate multicore tables and reentrancy structures.

## Risks
No upper-bound check against stack or memory end is performed. Allocation failure is impossible from this API shape, so heap/stack collision is a risk. Negative increments are not rejected.

## Test/Build Signals
Runtime allocation tests should stress concurrent `_sbrk_r` calls in multicore builds and check heap does not collide with stack for board memory layouts.
