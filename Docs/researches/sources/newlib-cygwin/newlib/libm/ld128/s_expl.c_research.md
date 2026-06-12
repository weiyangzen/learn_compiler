# Research: sources/newlib-cygwin/newlib/libm/ld128/s_expl.c

## Purpose
Implements quad-precision natural exponential functions, primarily `expl`, using the shared `k_expl.h` kernel.

## Important APIs/data structures
The public API is `expl(long double)`, with related support for `expm1l` where present in this source. It uses range constants for overflow/underflow, `__k_expl`, and high/low output pieces.

## Control flow
The implementation first handles tiny, huge, NaN, and infinity inputs. Normal finite inputs are reduced through `__k_expl`, then scaled by exponent manipulation. `expm1l`-style paths preserve cancellation for small arguments by using high/low kernel pieces.

## Dependencies
Depends on `math.h`, `math_private.h`, `fpmath.h`, and `k_expl.h`.

## Integration points
Provides public exponential routines for the `ld128` build and supplies behavior used indirectly by `tanhl`, `erfl`, and `powl`.

## Risks
Range constants must match quad limits. Small-argument cancellation and inexact/underflow flag behavior are easy to regress.

## Test/build signals
Tests should cover tiny values, near overflow threshold, near underflow threshold, exact zero, NaN/Inf, and consistency with `logl`/`powl` identities within expected ulp tolerance.
