# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/float/div.rs

## Purpose
This module implements soft-float division for f32, f64, and f128 using fixed-point reciprocal approximation and Newton-Raphson refinement.

## Important APIs/Data Structures
Important helpers are `div<F>`, `get_iterations`, `reciprocal_precision`, `c_hw`, and `next_guess`. Exported symbols include `__divsf3`, `__divdf3`, `__divtf3`/`__divkf3`, and ARM VFP passthrough variants.

## Control Flow
`div` handles NaN, infinity, zero, and denormal cases, normalizes significands, builds fixed-point divisor representation, computes an initial reciprocal approximation, refines it with half-width and full-width Newton iterations, biases the reciprocal downward for bounded error, multiplies by the dividend, adjusts exponent/normalization, handles overflow/underflow, and performs final next-after-style rounding using residual comparisons.

## Dependencies
It depends on `core::{mem::size_of, ops}` and `crate::support::{CastFrom, CastInto, DInt, Float, HInt, HalfRep, Int, MinInt}`.

## Integration Points
The module feeds compiler runtime division libcalls and ARM AEABI aliases. `builtins-test/tests/div_rem.rs` compares against native/apfloat division, with ARM subnormal flush exceptions.

## Risks
The reciprocal precision constants and iteration counts are mathematically coupled; altering them risks one-ULP or worse errors. f128 has an explicit extra half iteration and special rounding increments. Denormal and residual recomputation paths are correctness-sensitive.

## Test/Build Signals
Float division fuzz tests are the primary behavior signal. Release x86_64 heavy fuzzing is especially valuable because the algorithm has rare edge cases.
