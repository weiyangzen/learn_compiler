# Research: sources/rust/library/coretests/tests/fmt/float.rs

## Purpose

Tests floating-point formatting for `f32` and `f64`, including rounding ties to even and maximal precision exponential output.

## Important APIs and Data Structures

Important APIs are `core::fmt::{self, Write}`, format specifiers for default, precision, fixed, and exponential output, and helper `is_exponential`.

## Control Flow

Tests assert exact formatted strings for representative `f64` and `f32` values, tie-rounding cases, and high-precision exponential formatting. `is_exponential` checks whether output contains an exponent marker for max-precision cases.

## Dependencies

Depends on core formatting traits and floating-point formatter implementations.

## Integration Points

Loaded by `tests/fmt/mod.rs`. It is the float-specific correctness companion to formatting benchmarks.

## Risks

Exact decimal output is sensitive to float-to-decimal algorithm changes, though the public contract requires stable correct rounding. Max-precision tests can be long and brittle.

## Test and Build Signals

Test signal is passing exact string assertions and exponential-shape checks.
