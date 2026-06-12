# Research: sources/rust/library/alloctests/tests/sort/zipf.rs

## Purpose

This file implements a Zipf-distributed random number generator used by sort-pattern tests. It is based on rejection inversion and is adapted from the `rust-zipf` implementation, with support for all positive exponent values rather than only exponents greater than one.

## Important APIs/data structures

- `ZipfDistribution` stores `num_elements`, `exponent`, cached integral bounds, and the shortcut threshold `s`.
- `ZipfDistribution::new(num_elements, exponent)` validates positive inputs and precomputes the rejection-inversion constants.
- `ZipfDistribution::next<R: Rng>(&self, rng)` samples a rank in the inclusive range `1..=num_elements`.
- `impl rand::distr::Distribution<usize>` exposes the generator to the `rand` ecosystem through `sample`.
- `Debug` prints the exponent and element count without exposing the full cached numeric state.
- `h_integral`, `h`, and `h_integral_inv` implement the hat function, its integral, and inverse.
- `helper1` and `helper2` provide stable approximations for `log(1 + x) / x` and `(exp(x) - 1) / x` near zero.

## Control flow

Construction rejects zero element counts and non-positive exponents. Sampling draws a uniform floating-point value over the cached integral range, maps it through the inverse integral, clamps the candidate rank to valid bounds, rounds toward the nearest integer rank, and accepts the candidate if either the shortcut threshold or the full rejection condition passes. The loop repeats until a candidate is accepted.

## Dependencies

The implementation depends on `rand::Rng` and `rand::distr::Distribution`. It uses `std::cmp` inside sampling and `std::fmt` for the debug formatter. The math relies on `f64` methods including `ln`, `ln_1p`, `exp`, and `exp_m1`.

## Integration points

The direct consumer in this subset is the sort pattern generator path, where `patterns::random_zipf` can construct `ZipfDistribution` and feed samples into sort correctness, stability, and panic-safety tests. Because the public type implements `Distribution<usize>`, it also composes with normal `rand` sampling APIs.

## Risks

The algorithm is numerically delicate near exponent one and at large element counts. The helper functions mitigate cancellation near zero, but sampling still depends on floating-point clamping and rounding. `new` returns `Result<Self, ()>`, which keeps error reporting minimal. The sampler returns one-based ranks; callers expecting zero-based indexes must adjust.

## Test/build signals

This file contains no local `#[test]` functions. Its build signal is successful compilation with the `rand` API currently used by the test crate, and its behavioral signal comes indirectly from sort tests that use Zipf-distributed input patterns.
