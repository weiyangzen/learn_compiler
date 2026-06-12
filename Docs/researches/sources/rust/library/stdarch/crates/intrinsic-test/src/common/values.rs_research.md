# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/values.rs

## Purpose

`common/values.rs` stores deterministic scalar input patterns for generated intrinsic tests.

## Important APIs/Data Structures

The main API is `value_for_array(bits, index) -> u64`, backed by constant arrays `VALUES_5`, `VALUES_6`, `VALUES_7`, `VALUES_8`, `VALUES_16`, `VALUES_32`, and `VALUES_64`.

## Control Flow

`value_for_array` selects the value table for the requested bit width and returns an indexed test value. Type population code uses these values to fill static arrays for scalar and SIMD lanes.

## Dependencies

Dependencies are standard array indexing and callers in `intrinsic_helpers.rs`.

## Integration Points

It integrates with generated Rust input arrays, giving repeatable coverage of zeros, small values, signed-looking high-bit values, infinities/NaNs when interpreted as floats, and varied bit patterns.

## Risks

Risks include panics for unsupported bit widths or out-of-range indexes, accidental removal of edge-case patterns, and using integer bit patterns that produce awkward floating values.

## Test/Build Signals

Test/build signals are generated arrays compiling for all requested bit widths and comparison tests exercising stable deterministic inputs across C and Rust.
