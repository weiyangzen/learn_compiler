# Research: sources/newlib-cygwin/newlib/libm/ld128/e_powl.c

## Purpose
Implements `powl(long double x, long double y)` for IEEE quad-style long double.

## Important APIs/Data Structures
Uses `ieee_quad_shape_type` for bit access, coefficient arrays for log and exp rational approximations (`LN`, `LD`, `PN`, `PD`), split constants for `log2`, and helpers such as `floorl`, `sqrtl`, `scalbnl`, and `nan_mix`.

## Control Flow
Special cases handle zero exponent, `x == +/-1`, NaNs, infinities, zeros, and negative bases. For finite positive magnitude, it normalizes `x`, computes a split `log2(ax)`, multiplies by `y` with high/low parts, checks overflow/underflow, reduces the exponent, evaluates an exponential approximation, scales by powers of two, and applies the sign for odd integer negative-base powers.

## Dependencies
Includes `<float.h>`, `<math.h>`, and `../ld/math_private.h`; relies on quad-layout field names in `ieee_quad_shape_type`.

## Integration Points
Provides the ld128 public `powl` symbol used by libm and by functions that require long-double exponentiation.

## Risks
Integer classification of `y` for negative bases, overflow/underflow thresholds, and split-word rounding are delicate. Field-layout assumptions are specific to the quad format used by newlib.

## Test/Build Signals
Tests should cover all documented special cases, negative bases with odd/even/noninteger exponents, subnormal bases, huge exponents near overflow/underflow boundaries, and accuracy against a high-precision reference.
