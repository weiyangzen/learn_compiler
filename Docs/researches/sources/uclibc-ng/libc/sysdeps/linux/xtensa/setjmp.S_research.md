# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/setjmp.S

## Purpose

Implements Xtensa `_setjmp`, `setjmp`, and `__sigsetjmp` state capture for later `longjmp`.

## Important APIs/Data Structures

Exports `_setjmp`, `setjmp`, and `__sigsetjmp`, with hidden `_setjmp`. It records stack pointer, return PC, callee-saved registers, and window spill areas in the architecture-specific `jmp_buf`.

## Control Flow

`_setjmp`/`setjmp` enter the shared save path, spill register windows as needed, save caller state, and return zero. `__sigsetjmp` also handles the flag controlling signal-mask preservation.

## Dependencies

Depends on `sysdep.h`, Xtensa windowed/call0 ABI behavior, and the layout defined in `bits/setjmp.h` and consumed by `__longjmp.S`.

## Integration Points

Integrated with non-local goto APIs, BSD setjmp placeholder files, and unwind checks.

## Risks

The risk is incomplete window spilling or layout mismatch, which only appears under nested calls, alloca, or longjmp from deeper stacks.

## Test/Build Signals

Signals are assembly success and setjmp/longjmp tests for return values, nested frames, and signal-mask variants.
