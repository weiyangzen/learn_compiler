# Research: sources/rust/library/compiler-builtins/libm/src/math/k_cos.rs

## Purpose
Provides the private f64 cosine kernel on the reduced interval near `[-pi/4, pi/4]`.

## Important APIs/Data Structures
The crate-private API is `k_cos(x: f64, y: f64) -> f64`, where `y` is the tail from argument reduction. Constants `C1` through `C6` are the degree-14 polynomial coefficients.

## Control Flow
The function computes `z=x*x`, evaluates the cosine correction polynomial, forms `1 - z/2`, and adds compensation for rounding and the tail term `x*y`.

## Dependencies
No imports; callers provide already-reduced arguments.

## Integration Points
Used by `sin.rs`, `sincos.rs`, and gamma reflection code in `lgamma_r.rs`.

## Risks
Assumes the caller already bounded `x`; calling it outside the kernel interval invalidates the approximation. The compensation expression is arranged for ulp-level accuracy.

## Test/Build Signals
No inline tests. Private function supports optional `assert_no_panic`.
