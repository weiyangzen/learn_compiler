# Research: sources/newlib-cygwin/newlib/libm/ld/s_tanhl.c

## Purpose
Implements `tanhl(long double)` for both supported long double formats. It combines small-argument polynomial approximations with exponential-based formulas for medium inputs and saturation for large inputs.

## Important APIs/data structures
The exported API is `tanhl`. Internal helpers include `divl()` for compensated division and `k_hexpl()` from `k_expl.h` for high/low exponential evaluation. Coefficients `T3...` are selected by `LDBL_MANT_DIG`.

## Control flow
The function extracts the exponent/sign with `GET_LDBL_EXPSIGN`. It returns signed one for infinities and NaN-preserving results for NaNs. Tiny inputs return `x` while raising inexact when appropriate. Inputs below `0.25` use an odd polynomial for tanh. Larger finite inputs below about 40 use `exp(2|x|)` in high/low form and either compensated division or `1 - 1/(...)`. Very large inputs return `1 - tiny` with the original sign.

## Dependencies
Depends on `float.h`, `math.h`, `math_private.h`, `fpmath.h`, and `k_expl.h`. It requires `LDBL_MAX_EXP == 0x4000`.

## Integration points
Shares the exponential kernel with `expl`-family implementations and exposes the standard libm `tanhl` symbol.

## Risks
The file has format-specific polynomial blocks and threshold logic; changing thresholds can affect accuracy, inexact flags, or saturation behavior. `divl()` relies on `_2sumF` compensation.

## Test/build signals
Compile-time format checks are explicit. Tests should cover tiny values, polynomial range, transition near `0.25`, transition near `1.5`, saturation near `40`, infinities, NaNs, and sign symmetry.
