# Research: sources/newlib-cygwin/newlib/libc/machine/w65/smulhi3.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/w65/smulhi3.S` implements the W65 16-bit arithmetic helper exported from `smulhi3.S` for compiler runtime support.

## Important APIs and Data Structures

- Primary public symbols or entry points: `___smulhi3`.
- Assembly or exported labels detected: `___smulhi3`, `done`, `mult1`, `mult2`.
- Runtime helper APIs use compiler-known names such as `__divsi3`, `__modsi3`, `__udivsi3`, `__umodsi3`, `__mulsi3`, and `__cmpsi2`.

## Control Flow

The assembly helper exposes compiler runtime labels and implements the narrow arithmetic operation directly in W65 assembly so generated code can call it when the instruction set lacks a native operation.

## Dependencies

The file depends on compiler runtime helper naming conventions for W65 arithmetic lowering.

## Integration Points

This file supplies compiler runtime helpers that the W65 backend can reference for operations not directly available as single target instructions.

## Risks

Division by zero is not explicitly guarded in the helper code, and signed overflow corner cases follow the target/compiler runtime assumptions.

## Test and Build Signals

Source size signal: 20 lines. compiler-rt style tests should compare helper results against C operators over signed, unsigned, boundary, and shift-count cases.
