# Research: sources/rust/library/coretests/benches/num/int_pow/mod.rs

## Purpose

Benchmarks `i128` power operations with variable and constant bases across normal, wrapping, overflowing, checked, and saturating variants.

## Important APIs and Data Structures

Important constants are `ITERATIONS`, `IntType`, `EXPONENT_MAX`, and `MAX_BASE`. Important macros are `pow_bench_template!`, `inner_pow!`, `inner_wrapping!`, `inner_overflowing!`, `inner_checked_unwrapped!`, `inner_saturating!`, `make_const_base!`, and `variable_base!`.

## Control Flow

Each generated benchmark creates deterministic random base and exponent arrays, black-boxes references to them, and folds 128 operations into an accumulated `(value, overflow_flag)` pair. Constant-base variants use macro-generated `-7` and `-8` base expressions.

## Dependencies

Depends on `rand::Rng`, `crate::bench_rng`, `core::array::from_fn`, `test::{Bencher, black_box}`, and `i128` power APIs.

## Integration Points

Included by `num/mod.rs`. It measures expensive native integer multiplication paths, especially for `i128`.

## Risks

`pow` and checked-unwrapped variants can panic if input bounds are changed beyond the safe range. The comments document chosen limits that keep normal power within `i128` range.

## Test and Build Signals

Build signal is successful macro generation of all power variants. Runtime signal is benchmark output for variable-base and constant-base power workloads.
