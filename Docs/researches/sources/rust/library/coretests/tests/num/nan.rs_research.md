# Research: sources/rust/library/coretests/tests/num/nan.rs

## Purpose
This file verifies formatting stability for floating-point NaN values in the numeric test suite.

## Important APIs/Data Structures
The only API under test is `f64::NAN` formatting through `format!` with default display, lower exponential `{:e}`, and upper exponential `{:E}`.

## Control Flow
`test_nan` builds the string `"NaN"` and asserts that all three formatting modes produce exactly that value. There is no branching beyond assertion failure.

## Dependencies
It depends on Rust formatting machinery for `f64` and on the parent `num` module to include it.

## Integration Points
The test supplements broader float formatting and parsing coverage under `sources/rust/library/coretests/tests/num/mod.rs` and sibling float modules.

## Risks
The behavior is intentionally exact-string-sensitive. Any change to NaN display spelling, sign handling, locale assumptions, or exponent-format policy would fail this test.

## Test/Build Signals
Passing this test means all checked `Display`/exponential format paths render canonical `"NaN"` for `f64::NAN`.
