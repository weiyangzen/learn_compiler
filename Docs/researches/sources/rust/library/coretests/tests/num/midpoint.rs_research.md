# Research: sources/rust/library/coretests/tests/num/midpoint.rs

## Purpose
This file exhaustively tests midpoint expectations for 8-bit signed and unsigned integers. It validates obvious widened-arithmetic results, symmetry, and negation behavior.

## Important APIs and Data Structures
The tested APIs are `i8::midpoint` and `u8::midpoint`. The expected implementation for value results widens to `i16` or `u16`, adds the operands, divides by two, and casts back.

## Control Flow
`midpoint_obvious_impl_i8` and `midpoint_obvious_impl_u8` iterate every ordered pair of 8-bit values and compare midpoint against widened `(a + b) / 2`. `midpoint_order_expectation_i8` and `midpoint_order_expectation_u8` verify commutativity for all pairs. `midpoint_negative_expectation` iterates nonnegative `i8` pairs and checks `midpoint(-a, -b) == -midpoint(a, b)`.

## Dependencies
The file uses only primitive `i8`/`u8` ranges and `midpoint` methods. All tests are skipped under Miri because exhaustive nested loops are too slow.

## Integration Points
This file complements the macro-generated integer midpoint spot checks by providing exhaustive coverage for the smallest integer widths.

## Risks
Coverage is absent under Miri due to `#[cfg(not(miri))]`. The expected widened implementation encodes truncation behavior, so any intentional semantic change to midpoint rounding would require updating these tests.

## Test/Build Signals
Passing tests indicate integer midpoint is overflow-safe, symmetric, and sign-consistent for all `i8` and `u8` operand pairs.
