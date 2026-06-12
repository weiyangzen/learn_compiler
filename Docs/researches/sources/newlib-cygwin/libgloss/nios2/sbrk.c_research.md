# Research: sources/newlib-cygwin/libgloss/nios2/sbrk.c

## Purpose
Implements a simple bump-pointer heap for Nios II bare-metal/newlib allocation.

## Important APIs/Data Structures
Exports `void *sbrk(int nbytes)`. Uses linker-provided aligned symbols `__heap_start` and `__heap_end` plus a static `heap` pointer.

## Control Flow
The function saves the current heap pointer, computes `heap + nbytes`, rejects negative increments or growth past `__heap_end` with `ENOMEM`, otherwise advances the static pointer and returns the previous base.

## Dependencies
Depends on linker script symbols and `<errno.h>`.

## Integration Points
Feeds malloc/newlib allocation in Nios II libgloss programs.

## Risks
No locking is present, so concurrent or interrupt-side allocation is unsafe. Negative shrink is unsupported. Overflow in `heap + nbytes` is not explicitly checked.

## Test/Build Signals
Link tests must provide `__heap_start`/`__heap_end`. Runtime allocation tests should cover normal growth, boundary exhaustion, and negative requests.
