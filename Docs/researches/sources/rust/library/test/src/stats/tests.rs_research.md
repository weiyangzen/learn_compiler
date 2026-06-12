# Research: sources/rust/library/test/src/stats/tests.rs

## Purpose
Tests statistical calculations used by libtest benchmarks.

## Important APIs/data structures
Uses `Summary`, the `Stats` trait methods, and benchmark functions taking `test::test::Bencher`.

## Control flow
`check` validates sample summaries against expected values. Individual tests cover normal, exponential, binomial, poisson, and uniform sample sets, min/max with NaN, robust summation edge cases, and benchmark helper functions.

## Dependencies
Depends on `super::*`, `std::io`, and the test crate's `Bencher`.

## Integration points
Runs under `#[cfg(test)]` from `stats.rs`, protecting benchmark statistics used by `bench.rs`.

## Risks
Floating-point expected values can be sensitive to algorithm changes. The test data is fixed and may not cover every NaN/inf case called out in `stats.rs`.

## Test/build signals
These are the direct test signals for statistics. Passing them indicates percentile, quartile, variance, and summation behavior stayed compatible.
