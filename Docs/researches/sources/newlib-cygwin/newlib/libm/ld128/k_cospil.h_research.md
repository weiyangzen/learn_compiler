# Research: sources/newlib-cygwin/newlib/libm/ld128/k_cospil.h

## Purpose
Defines the inline helper `__kernel_cospil(long double x)` for computing `cos(pi*x)` on a small reduced fraction in ld128 code.

## Important APIs/Data Structures
Splits `x` into `hi` and `lo` using a double cast, multiplies by split `pi_hi`/`pi_lo`, applies `_2sumF`, and calls `__kernel_cosl()`.

## Control Flow
The helper performs deterministic argument splitting and then delegates the polynomial evaluation to the cosine kernel.

## Dependencies
Requires enclosing source files to define `pi_hi` and `pi_lo` and include `_2sumF`/`__kernel_cosl()` declarations.

## Integration Points
Included by ld128 `s_cospil.c` and `s_sinpil.c` for quadrant-reduced sinpi/cospi evaluation.

## Risks
The header has no include guard and is meant for controlled inclusion. Incorrect `pi_hi`/`pi_lo` definitions or missing kernel declarations would break compilation or accuracy.

## Test/Build Signals
Consumer tests should verify `cos(pi*x)` for reduced fractions around `0`, `0.25`, and `0.5`, including cases where `x` is not exactly representable as double.
