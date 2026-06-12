# Research: sources/newlib-cygwin/newlib/libc/machine/w65/cmpsi.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/w65/cmpsi.c` implements the W65 32-bit comparison helper `__cmpsi2` used by compiler-generated code.

## Important APIs and Data Structures

- Primary public symbols or entry points: `__cmpsi2`.
- Runtime helper APIs use compiler-known names such as `__divsi3`, `__modsi3`, `__udivsi3`, `__umodsi3`, `__mulsi3`, and `__cmpsi2`.

## Control Flow

`__cmpsi2` views the 32-bit operand as high and low 16-bit words, compares the signed high word first, compares the unsigned low word on equality, and returns 0, 1, or 2 for less, equal, or greater.

## Dependencies

The file depends on compiler runtime helper naming conventions for W65 arithmetic lowering.

## Integration Points

This file supplies compiler runtime helpers that the W65 backend can reference for operations not directly available as single target instructions.

## Risks

Division by zero is not explicitly guarded in the helper code, and signed overflow corner cases follow the target/compiler runtime assumptions.

## Test and Build Signals

Source size signal: 28 lines. compiler-rt style tests should compare helper results against C operators over signed, unsigned, boundary, and shift-count cases.
