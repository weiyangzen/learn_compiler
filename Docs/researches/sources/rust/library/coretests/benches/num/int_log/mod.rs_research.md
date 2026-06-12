# Research: sources/rust/library/coretests/benches/num/int_log/mod.rs

## Purpose

Benchmarks integer logarithm methods `ilog10` and `ilog` for unsigned integer types under predictable, random, small-random, and geometric workloads.

## Important APIs and Data Structures

Important macros are `int_log10_bench!` and `int_log_bench!`. They generate benches for `u8`, `u16`, `u32`, `u64`, and `u128`.

## Control Flow

`ilog10` predictable benches shift values through byte positions; random benches create exponentially distributed values. `ilog` benches create random bases and values, small ranges, and geometric exact powers for selected bases, then loop over combinations inside `Bencher::iter`.

## Dependencies

Depends on `rand::Rng`, `crate::bench_rng`, `test::{Bencher, black_box}`, and unsigned integer `ilog10`, `ilog`, and `pow` methods.

## Integration Points

Included by `num/mod.rs` as part of numeric benchmark coverage.

## Risks

The random generation avoids zero and too-small bases, so panic paths are intentionally excluded. Nested loops in `ilog` random benches are much heavier than `ilog10` benches.

## Test and Build Signals

Build signal is availability of integer log APIs. Runtime signal is per-type timing for predictable, random, small-random, and geometric log workloads.
