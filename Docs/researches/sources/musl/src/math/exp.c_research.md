# Research: sources/musl/src/math/exp.c

## Purpose
This double-precision source implements the natural exponential using table-based range reduction and a short polynomial.

## Important APIs/Data Structures
Functions/symbols: `specialcase, top12, exp`. Precision/family: double-precision `exp`. preprocessor constants describe table sizes, polynomial orders, or ABI aliases. Key macros: `N, InvLn2N, NegLn2hiN, NegLn2loN, Shift, T, C2, C3`.

## Control Flow
The function screens tiny and huge inputs, reduces the argument to an integer table index plus small residual, reconstructs a scale from table bits, evaluates a polynomial, and diverts overflow or subnormal cases through a special-case helper.

## Dependencies
Direct includes: `math.h, stdint.h, libm.h, exp_data.h`. Internal/helper references observed: exp, __math_oflow, __math_uflow, fp_force_eval, asuint64, asdouble.

## Integration Points
exports or defines `specialcase, top12, exp`; shares table data with sibling exponential/power implementations; relies on musl `libm.h` bit helpers and internal kernels

## Risks
The main risks are ulp regressions at interval boundaries, incorrect subnormal scaling, missed overflow/underflow signaling, NaN payload/sign handling changes, and accidental coefficient edits.

## Test/Build Signals
build this file through the musl libm target for the relevant precision and architecture; compare against known libm edge cases for zero, subnormal, infinity, NaN, and sign preservation; run ulp-oriented libm vectors near approximation breakpoints and overflow/underflow thresholds. Source size signal: 134 lines, so review depth should match the concentrated numerical surface rather than raw file size.
