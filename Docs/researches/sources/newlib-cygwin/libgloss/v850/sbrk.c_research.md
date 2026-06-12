# Research: sources/newlib-cygwin/libgloss/v850/sbrk.c

## Purpose

`sbrk.c` implements V850 heap growth for newlib allocation using linker-provided heap start and a stack-collision check.

## Important APIs/Data Structures

- Entry point: `_sbrk(int incr)` returning `caddr_t`.
- Linker symbol: `heap_start`.
- Static state: `heap_end`.
- Collision path writes `Heap and stack collision` through `_write` and calls `abort()`.

## Control Flow

On first use, `_sbrk` initializes `heap_end` to `heap_start`. It records the previous break, compares `heap_end + incr` against the current stack address approximation, aborts on collision, otherwise advances `heap_end` and returns the previous break.

## Dependencies

It depends on the linker script defining `heap_start`, on `_write` for diagnostics, and on `<stdlib.h>` for `abort`.

## Integration Points

Newlib `malloc` and related allocation routines call `_sbrk` to obtain memory in V850 simulator programs.

## Risks

The stack check uses the address of a local variable, which is conventional but target-stack-direction dependent. Negative increments are not explicitly constrained. Failure aborts instead of returning `(caddr_t)-1` with `ENOMEM`.

## Test/Build Signals

Allocation tests should grow the heap normally, and a stress test can verify that a collision emits the diagnostic and terminates.
