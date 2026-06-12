# Research: sources/rust/library/coretests/benches/num/int_sqrt/mod.rs

## Purpose

Benchmarks unsigned integer square root methods across predictable, exponentially distributed, small, and uniform inputs.

## Important APIs and Data Structures

The central API is `int_sqrt_bench!`, which generates four benchmarks each for `u8`, `u16`, `u32`, `u64`, and `u128`, all calling `.isqrt()`.

## Control Flow

Predictable benches shift numbers through byte positions. Random benches precompute vectors from `crate::bench_rng`, then benchmark iteration loops over references and calls `isqrt` through `black_box`.

## Dependencies

Depends on `std::iter`, `rand::Rng`, `crate::bench_rng`, `test::{Bencher, black_box}`, and unsigned integer `isqrt`.

## Integration Points

Included by `num/mod.rs` and complements integer log/pow benchmark coverage.

## Risks

The uniform benchmark comment says exponentially distributed although it uses `random_iter`; comments and distribution should be interpreted carefully. Inputs are unsigned only, so no signed behavior is measured.

## Test and Build Signals

Build signal is availability of `isqrt` for all target unsigned types. Runtime signal is per-type predictable, random, small-random, and uniform benchmark timing.
