# Research: sources/rust/library/coretests/benches/num/dec2flt/mod.rs

## Purpose

Benchmarks decimal-string-to-`f64` parsing across simple, long, exponent, and boundary values.

## Important APIs and Data Structures

The public surface is a set of `#[bench]` functions named for representative inputs: zero, integer 42, a huge integer, short decimal, long and short pi, `1e150`, a long decimal with exponent, min subnormal, min normal, and max finite `f64`.

## Control Flow

Each benchmark black-boxes a string literal and calls `.parse::<f64>()` inside the benchmark iteration.

## Dependencies

Depends on `test::{Bencher, black_box}` and the standard `FromStr` implementation for `f64`.

## Integration Points

Included through `num/mod.rs` as the decimal-to-float benchmark module. It complements the float-to-decimal benches under `flt2dec`.

## Risks

Only `f64` is measured, and results are parse-result values rather than asserted exact outputs. Fixed literals focus on known important paths but do not cover malformed input.

## Test and Build Signals

Build signal is successful parsing API compilation. Runtime signal is benchmark timing for each decimal input category.
