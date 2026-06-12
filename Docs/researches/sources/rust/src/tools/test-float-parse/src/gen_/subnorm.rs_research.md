# Research: sources/rust/src/tools/test-float-parse/src/gen_/subnorm.rs

## Purpose

This module targets subnormal floating-point values through a small edge-case set and a bounded complete range of low subnormal bit patterns.

## Important APIs and Data Structures

Important structures are `SubnormEdgeCases<F>`, `SubnormComplete<F>`, `edge_cases`, `F::MAN_BITS`, `F::MAN_MASK`, and `F::from_bits`. Both generators write float values in exponential notation.

## Control Flow

`SubnormEdgeCases` iterates a fixed array of mantissa patterns, while `SubnormComplete` builds an inclusive integer range from zero through either `1 << 22` or the maximum mantissa value for smaller formats. Each integer is converted into a float bit pattern.

## Dependencies

Dependencies are `Float`, `Generator`, `Int`, `RangeInclusive`, and standard formatting. The complete generator requires range iteration over the float's integer type.

## Integration Points

It integrates with the main runner as `subnormal edge cases` and `subnormal`, giving the validator dense coverage near underflow and minimum-positive boundaries.

## Risks

Risks include duplicate entries in the edge-case array and a practical coverage cap for wider mantissas. Comments in `edge_cases` appear to describe some intended bit patterns more broadly than the repeated expression currently generates.

## Test and Build Signals

Signals are targeted subnormal test runs, executed-count checks, and validator failures around zero cutoffs, min-subnormal rounding, and underflow.
