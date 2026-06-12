# Research: sources/newlib-cygwin/newlib/libc/machine/w65/divsi3.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/w65/divsi3.c` implements W65 signed and unsigned 32-bit divide/modulo helper routines with a shift-subtract divider.

## Important APIs and Data Structures

- Primary public symbols or entry points: `__divsi3`, `__modsi3`, `__udivsi3`, `__umodsi3`.
- Important macros: `divnorm`, `exitdiv`.
- Runtime helper APIs use compiler-known names such as `__divsi3`, `__modsi3`, `__udivsi3`, `__umodsi3`, `__mulsi3`, and `__cmpsi2`.

## Control Flow

`divmodsi4` left-shifts the denominator and bit marker until aligned with the numerator, then shifts back while subtracting to build quotient or remainder. Signed wrappers normalize signs before division and restore the quotient or remainder sign afterward.

## Dependencies

The file depends on compiler runtime helper naming conventions for W65 arithmetic lowering.

## Integration Points

This file supplies compiler runtime helpers that the W65 backend can reference for operations not directly available as single target instructions.

## Risks

Division by zero is not explicitly guarded in the helper code, and signed overflow corner cases follow the target/compiler runtime assumptions.

## Test and Build Signals

Source size signal: 134 lines. compiler-rt style tests should compare helper results against C operators over signed, unsigned, boundary, and shift-count cases.
