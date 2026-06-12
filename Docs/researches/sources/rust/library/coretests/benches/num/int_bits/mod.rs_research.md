# Research: sources/rust/library/coretests/benches/num/int_bits/mod.rs

## Purpose

Benchmarks integer bit extraction and deposit operations for multiple unsigned integer widths and mask stability patterns.

## Important APIs and Data Structures

Important macros are `bench_template!`, `bench_type!`, and `bench_mask_kind!`. Data constants and aliases include `BYTES`, per-type `ITERATIONS`, `Data`, and `U`. The operations are `U::extract_bits` and `U::deposit_bits`.

## Control Flow

For each unsigned type, the macros create modules for constant, invariant, and variable masks. Each benchmark generates random source arrays with `crate::bench_rng`, fixes one invariant mask, black-boxes a function pointer to a vectorized loop, and repeatedly fills the destination array.

## Dependencies

Depends on `rand::distr::{Distribution, Uniform}`, `crate::bench_rng`, `test::black_box`, first-chunk array APIs, and unsigned integer bit helper methods.

## Integration Points

Included by `num/mod.rs`. It provides performance signals for bigint helper methods and optimizer vectorization over integer arrays.

## Risks

Generated random data is deterministic but still synthetic. The function-pointer black box is intended to constrain optimization; changing it can alter whether loops vectorize.

## Test and Build Signals

Build signal is successful use of `bigint_helper_methods` and array chunk APIs. Runtime signal is benchmarks per type, operation, and mask kind.
