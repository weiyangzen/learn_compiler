# Research: sources/rust/library/coretests/tests/time.rs

## Purpose

This file is a broad behavioral test suite for `core::time::Duration`. It validates constructors, normalization, arithmetic, checked and saturating variants, division by durations, iterator summation, debug formatting, const evaluation support, and floating-point conversion boundary behavior.

## Important APIs and Data Structures

- `core::time::Duration`: the sole tested type.
- Constructors and constants: `Duration::new`, `ZERO`, `MAX`, `SECOND`, `NANOSECOND`, `from_secs`, `from_millis`, `from_micros`, `from_nanos`, `from_nanos_u128`, `from_mins`, `from_hours`, `from_days`, and `from_weeks`.
- Accessors: `as_secs`, `as_millis`, `as_micros`, `as_nanos`, `subsec_millis`, `subsec_micros`, `subsec_nanos`, `as_secs_f32`, and `as_secs_f64`.
- Arithmetic APIs: `abs_diff`, `checked_add`, `saturating_add`, `checked_sub`, `saturating_sub`, `checked_mul`, `saturating_mul`, `checked_div`, `div_duration_f32`, `div_duration_f64`, `mul_f64`, and `div_f64`.
- Trait behavior: `Add`, `Sub`, `Mul<u32>`, `Div<u32>`, `Sum`, and `Debug` formatting.

## Control Flow

- Constructor tests first verify basic creation, normalization from subsecond units, and panic-on-overflow paths for large second, minute, hour, day, week, and `u128` nanosecond inputs.
- Accessor tests check whole-second and subsecond extraction across values below and above unit boundaries.
- Arithmetic tests cover addition, subtraction with borrowing, multiplication normalization, integer division truncation, checked overflow/underflow returning `None`, and saturating behavior clamping to `ZERO` or `MAX`.
- Duration-ratio tests check float division results for zero, infinity, NaN, ordinary ratios, and extreme values without requiring exact precision at the extremes.
- Summation verifies that `Iterator::sum::<Duration>()` carries accumulated nanoseconds into seconds correctly.
- Debug formatting tests exercise unit selection from nanoseconds through seconds, precision rounding, padding/alignment, extreme-value rounding near `u64::MAX`, high precision output, and round-to-even ties.
- `duration_const` defines many `const` values to ensure selected constructors, accessors, checked operations, saturating operations, and duration-ratio APIs are accepted in const contexts.
- Floating-point boundary tests check negative zero handling, panic messages for NaN, infinities, negative values, division by zero variants, and edge constants derived from `Duration::MAX`.

## Dependencies

- Imports only `core::time::Duration`.
- Uses Rust test harness attributes including `#[test]` and `#[should_panic]`.
- Uses standard formatting through `format!`, iterator summation, floating-point constants/methods such as `INFINITY`, `NEG_INFINITY`, `MANTISSA_DIGITS`, `next_up`, `next_down`, `recip`, `ilog2`, and `powf`.
- Does not depend on local helper modules or fixtures.

## Integration Points

- Connects `Duration`'s internal second/nanosecond normalization to public constructors, arithmetic operators, and formatting.
- Exercises panic contracts and panic messages for overflow and invalid floating-point operations, which are externally observable behavior.
- Validates trait integrations that downstream code commonly relies on: arithmetic operators, `Iterator::sum`, and `Debug`.
- Const tests provide a compiler-facing integration signal that selected APIs remain usable during constant evaluation.

## Risks

- Some floating-point extreme assertions intentionally avoid exact accuracy checks; they primarily catch panics, gross ordering mistakes, and boundary regressions.
- Formatting expectations include the microsecond symbol `µs`, so output encoding and exact display strings matter.
- `#[should_panic(expected = ...)]` tests are sensitive to panic text changes as well as behavior.
- The test suite is comprehensive for specific examples, but it is example-based rather than property-based; untested combinations of large seconds and subsecond carry could still regress.
- Several const floating-point constructors and operations are commented out behind FIXME notes, so this file documents gaps in current const coverage.

## Test and Build Signals

- Passing tests signal that `Duration` maintains expected normalization, overflow handling, arithmetic semantics, formatting, and selected const behavior.
- Panic tests must panic for the intended reasons; unexpected success or changed panic messages indicate a contract change or regression.
- Formatting tests are strong regression signals for public `Debug` output, including precision, alignment, and rounding behavior.
- The file should build in the coretests environment without external data or platform-specific setup.
