# Research: sources/rust/compiler/rustc_data_structures/src/base_n/tests.rs

## Purpose

`base_n/tests.rs` verifies base-N integer encoding for supported integer widths and base ranges that can be parsed by `from_str_radix`.

## Important APIs/Data Structures

- `limits` checks `u128::MAX`, `u64::MAX`, and `u32::MAX` in base 36.
- `test_to_base` defines a helper that validates both variable-width and fixed-width encodings.
- Test inputs cover small values, `u64::MAX`, `u128::MAX`, and a loop of multiples of 983.

## Control Flow

Each test encodes a number with `to_base` or `to_base_fixed_len`, parses the resulting string back with `u128::from_str_radix`, and asserts the original number is recovered. The loop count is reduced under Miri to keep interpretation cost bounded.

## Dependencies

The tests depend on `super::*`, the `ToBaseN` trait implementations, and standard `u128::from_str_radix` support for bases through 36.

## Integration Points

They are compiled by `#[cfg(test)] mod tests` in `base_n.rs` and exercise the public encoding API.

## Risks

The tests only cover bases `2..37` because `from_str_radix` cannot parse the custom base-64 alphabet. They do not explicitly assert panic behavior for invalid bases.

## Test/Build Signals

`cargo test -p rustc_data_structures base_n` or rustbuild unit-test runs should execute `limits` and `test_to_base`; Miri runs use the smaller iteration count.
