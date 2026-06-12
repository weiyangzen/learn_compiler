# Research: sources/rust/library/compiler-builtins/libm/src/math/erf.rs

## Purpose

Implements double-precision error function and complementary error function support.

## Important APIs/Data Structures

`erf(x)`, helper approximations `erfc1` and `erfc2`, and coefficient families for small, near-one, and asymptotic ranges.

## Control Flow

Classifies by |x|, uses rational approximation for small inputs, approximates erfc around 1 or with asymptotic `exp` expressions for larger inputs, and restores sign for erf.

## Dependencies

Depends on `exp`, `fabs`, `get_high_word`, and `with_set_low_word`.

## Integration Points

Public f64 `erf`; helper logic mirrors `erff` and supports erfc-style computations internally.

## Risks

Many coefficient ranges and split-square exponential correction are high-risk; large negative erfc behavior is especially subtle.

## Test/Build Signals

No local tests; reference coverage should span all documented intervals, infinities, NaNs, and sign symmetry.
