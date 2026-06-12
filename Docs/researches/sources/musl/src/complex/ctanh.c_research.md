# Research: sources/musl/src/complex/ctanh.c

## Purpose
Implements the double-precision complex hyperbolic tangent, including explicit IEEE special-case handling before applying Kahan's stable formula for finite inputs.

## Important APIs/Data Structures
The primary C symbols defined here are `ctanh`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 130 source lines, so its build footprint is medium within this subset.

## Control Flow
The function first splits real and imaginary parts, handles NaN/infinity/large-magnitude cases explicitly, then evaluates the finite mathematical formula and returns a constructed complex result.

## Dependencies
Direct includes: `complex_impl.h`.

## Integration Points
Exports or defines `ctanh` for the corresponding public or hidden libc interface. The report is based only on this assigned source file's visible implementation and include list.

## Risks
IEEE NaN, signed-zero, infinity, overflow, and branch-cut behavior are easy to regress with algebraic simplification.

## Test/Build Signals
Build with libm complex tests and compare finite/special values, signed zeros, infinities, and NaNs against expected C99 behavior.
