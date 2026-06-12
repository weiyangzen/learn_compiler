# Research: sources/newlib-cygwin/libgloss/rx/sbrk.c

## Purpose
This file implements RX heap growth for `malloc` and related allocators.

## Important APIs/Data Structures
It exports `_sbrk(int adj)` and a weak alias `sbrk`. It uses the linker symbol `end`, a static `heap` pointer initialized to `&end`, and external `__set_heaptop(void *)`.

## Control Flow
`_sbrk` saves the current heap pointer as the return value, increments the static heap by `adj`, calls `__set_heaptop` with the new value, and returns the old pointer.

## Dependencies
It depends on the linker-provided `end` symbol and `heaptop.S`'s monitor call. There is no direct include dependency beyond the external declaration.

## Integration Points
Newlib allocation code uses this as the RX backend for dynamic memory. The heaptop notification lets the simulator or monitor track heap extent.

## Risks
There is no collision check against stack or RAM limits, no negative-adjust validation, and no errno reporting on exhaustion. Heap safety is delegated to the linker layout and runtime environment.

## Test/Build Signals
Build signals are link resolution for `end` and `__set_heaptop`. Runtime checks should allocate repeatedly and verify returned regions do not overlap stack or static data for the chosen linker script.
