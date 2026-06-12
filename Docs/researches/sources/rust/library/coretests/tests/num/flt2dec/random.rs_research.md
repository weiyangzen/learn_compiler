# Research: sources/rust/library/coretests/tests/num/flt2dec/random.rs

## Purpose
This file performs randomized and optional exhaustive equivalence tests between optimized Grisu float-to-decimal formatting and the Dragon fallback. It focuses on proving that optimized paths either match the fallback exactly or explicitly decline by returning `None`.

## Important APIs and Data Structures
The generic `iterate` function drives equivalence checks. It accepts an optional formatter `f`, a fallback formatter `g`, a buffer length `k`, a sample count, and a generator of `Decoded` values. It tracks passed and ignored cases and reports mismatches with decoded input and generated digits.

The file uses `format_shortest_opt` and `format_exact_opt` from `flt2dec::strategy::grisu`, Dragon fallback functions from `flt2dec::strategy::dragon`, and `Decoded`/`DecodableFloat`/`decode` from `flt2dec`.

## Control Flow
Random tests sample positive finite bit patterns for `f16`, `f32`, or `f64`, decode them, and compare Grisu output against Dragon output. Exhaustive helpers iterate every positive finite `f16` or `f32` bit pattern. Public tests run shortest random equivalence, target-gated `f16` exhaustive shortest equivalence, ignored expensive `f32`/`f64` stress tests, and exact-format random equivalence across digit buffer sizes `1..21`.

## Dependencies
The file is disabled on `wasm32`. It uses `rand::distr::Uniform`, `crate::test_rng`, `MaybeUninit` digit buffers, `str::from_utf8` for diagnostics, and target-gated `f16` support.

## Integration Points
This file is a submodule of `flt2dec/mod.rs` and cross-checks the optimized Grisu strategy against the Dragon strategy. It complements deterministic sanity tests by covering many decoded mantissa/exponent combinations.

## Risks
The most exhaustive tests are ignored because they are extremely expensive; normal test runs only sample the space. Random sampling depends on the repository test RNG, and Miri reduces sample counts heavily. The equivalence contract allows `None` from optimized Grisu, so this file validates correctness but not maximum optimization coverage.

## Test/Build Signals
Passing tests indicate optimized shortest and exact formatters match Dragon for all non-ignored sampled cases and that expected ignored counts for exhaustive `f16`/`f32` helpers remain stable when those helpers are run.
