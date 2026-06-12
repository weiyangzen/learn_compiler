# Research: sources/newlib-cygwin/newlib/libm/ld80/k_expl.h

## Purpose
Defines shared ld80 exponential kernels for `expl`, `exp2l`, `tanhl`, and complex exponential scaling.

## Important APIs/data structures
Inline APIs include `__k_expl`, `k_hexpl`, `hexpl`, and optionally `__ldexp_cexpl`. It uses `INTERVALS = 128`, split `ln2/128`, polynomial coefficients `A2...A6`, and a table of double high/low `2^(i/128)` values.

## Control flow
`__k_expl` reduces the input into table index, residual, and binary exponent; evaluates a small polynomial; and returns high/low pieces. `k_hexpl` and `hexpl` scale those pieces for hyperbolic and direct exponential use.

## Dependencies
Depends on exponent macros, `SET_LDBL_EXPSIGN`, `SET_FLOAT_WORD`, and rounding helpers from the including libm environment.

## Integration points
Included by ld80 exponential source files and by shared `tanhl` when building 80-bit long double.

## Risks
Table values and polynomial degree differ from ld128. Scaling paths directly manipulate exponent fields and are sensitive to underflow/overflow boundaries.

## Test/build signals
Tests should cover exponential functions at table endpoints, tiny arguments, overflow/underflow thresholds, and `tanhl` medium-input behavior.
