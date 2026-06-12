# Research: sources/newlib-cygwin/newlib/libc/machine/w65/mulsi3.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/w65/mulsi3.c` implements the W65 32-bit multiply helper `__mulsi3` with a shift-add loop.

## Important APIs and Data Structures

- Primary public symbols or entry points: `__mulsi3`.
- Runtime helper APIs use compiler-known names such as `__divsi3`, `__modsi3`, `__udivsi3`, `__umodsi3`, `__mulsi3`, and `__cmpsi2`.

## Control Flow

`__mulsi3` repeatedly tests the low bit of the multiplier, adds the current multiplicand into the result when set, then shifts multiplicand left and multiplier right until no bits remain.

## Dependencies

The file depends on compiler runtime helper naming conventions for W65 arithmetic lowering.

## Integration Points

This file supplies compiler runtime helpers that the W65 backend can reference for operations not directly available as single target instructions.

## Risks

Division by zero is not explicitly guarded in the helper code, and signed overflow corner cases follow the target/compiler runtime assumptions.

## Test and Build Signals

Source size signal: 17 lines. compiler-rt style tests should compare helper results against C operators over signed, unsigned, boundary, and shift-count cases.
