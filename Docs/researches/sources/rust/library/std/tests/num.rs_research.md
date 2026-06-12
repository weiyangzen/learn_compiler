# Research: sources/rust/library/std/tests/num.rs

## Purpose
This file tests integer helper methods around saturation, checked arithmetic, powers of two, exponentiation, and string conversion/parsing at numeric boundaries.

## Important APIs/Data Structures
It exercises `saturating_add`, `saturating_sub`, `checked_add`, `checked_sub`, `checked_mul`, `is_power_of_two`, `next_power_of_two`, `checked_next_power_of_two`, `pow`, `to_string`, `wrapping_add`, and `FromStr`. Macros generate repeated power-of-two tests across unsigned integer types.

## Control Flow
Each test enumerates boundary cases. Saturating tests cover overflow and underflow for signed and unsigned integers. Checked tests walk values near `usize::MAX`. Power-of-two macros test zero, small values, and high-bit boundaries. `test_pow` compares method output with a naive multiplication fold. Conversion tests check maximum unsigned values, wraparound to zero, overflow parsing, and rejection of negative strings for unsigned types.

## Dependencies
The file uses `std::ops::Mul` for the naive power helper and `std::str::FromStr` through a small `from_str` wrapper.

## Integration Points
These tests cover primitive integer inherent methods, formatting, and parsing implementations that are provided by core/std but used pervasively by downstream code.

## Risks
Boundary arithmetic can regress through optimization changes, platform-width assumptions, or parser changes. The tests focus on representative unsigned widths and `usize`/`isize`; they do not cover every integer type for every operation.

## Test/Build Signals
Assertions are direct expected-value checks. Failures identify a specific arithmetic family or conversion path.
