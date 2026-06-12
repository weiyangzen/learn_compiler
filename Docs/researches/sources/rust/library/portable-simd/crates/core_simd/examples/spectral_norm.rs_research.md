# Research: sources/rust/library/portable-simd/crates/core_simd/examples/spectral_norm.rs

## Purpose
This example computes a spectral norm approximation while using portable SIMD for pairs of `f64` values in the matrix-vector multiplication kernels.

## Important APIs/Data Structures
The helper `a(i, j)` computes the implicit matrix element. `mult_av`, `mult_atv`, and `mult_atav` perform matrix-vector and transposed matrix-vector products. `spectral_norm` runs the iterative approximation, and `dot` computes scalar dot products. SIMD usage centers on `f64x2::from_slice`, `f64x2::from_array`, vector division/addition, and `reduce_sum`.

## Control Flow
`spectral_norm` requires an even length, initializes vectors, performs ten alternating applications of `A^T A`, then returns the square root of `dot(u, v) / dot(v, v)`. The SIMD multiply functions iterate over input slices two values at a time and reduce each row sum.

## Dependencies
It depends on nightly `portable_simd`, `core_simd::simd::prelude::*`, the standard library `Vec`, and scalar `sqrt`.

## Integration Points
The example validates slice-to-vector loading, two-lane floating arithmetic, reductions, and a mix of manual SIMD loops with scalar iterator code.

## Risks
Only even lengths are accepted. `f64x2::from_slice(&v[j..])` relies on the loop invariant that at least two elements remain. Floating-point results are sensitive to evaluation order and platform math behavior.

## Test/Build Signals
`cargo test --example spectral_norm` checks that `spectral_norm(100)` formats to `1.274219991` with nine fractional digits.
