# Research: sources/newlib-cygwin/newlib/libc/stdlib/abs.c

## Purpose
`abs.c` implements integer absolute value for `int`.

## Important APIs/Data Structures
`abs(int i)` returns `i < 0 ? -i : i`.

## Control Flow
Control is a single conditional expression: negative inputs are negated and nonnegative inputs are returned unchanged.

## Dependencies
It depends only on `stdlib.h`.

## Integration Points
This is the ANSI `abs` stdlib entry point; related wider variants are separate files.

## Risks
The C expression overflows for `INT_MIN` on two's-complement targets, which is the usual standard-library edge case. No errno or diagnostics are involved.

## Test/Build Signals
Tests should cover negative, zero, positive, and implementation-defined/undefined boundary behavior for the most negative integer.
