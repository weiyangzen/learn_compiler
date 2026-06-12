# Research: sources/newlib-cygwin/newlib/libm/ld128/s_exp2l.c

## Purpose
Implements quad-precision `exp2l(x)`, computing `2**x` with range reduction, lookup tables, and polynomial correction.

## Important APIs/data structures
The exported API is `exp2l`. The file uses table-driven interval constants and polynomial coefficients tailored to IEEE quad. It manipulates long double exponent/sign fields for final scaling.

## Control flow
The implementation handles special values and range limits, reduces `x` into an integer exponent plus a small fractional part, evaluates a polynomial/table approximation for the fractional power, and scales the result. Extreme positive inputs overflow and extreme negative inputs underflow.

## Dependencies
Depends on `math.h`, `math_private.h`, `fpmath.h`, rounding helpers, and long double word manipulation macros.

## Integration points
Compiled as part of `ld128` public libm sources and shares design with `s_expl.c`/`k_expl.h`.

## Risks
Overflow/underflow thresholds and direct exponent construction are precision- and format-specific. Table indexing must stay aligned with the chosen interval count.

## Test/build signals
Tests should include integer exponents, fractional endpoints between table intervals, subnormal results, overflow boundary, underflow boundary, NaN, and infinities.
