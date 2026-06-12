# Research: sources/rust/library/coretests/tests/num/uint_macros.rs

## Purpose
This file defines `uint_module!`, the shared macro that generates the unsigned primitive test suites for `u8`, `u16`, `u32`, `u64`, and `u128`.

## Important APIs/Data Structures
The macro imports `ParseIntError`, bitwise traits, and `crate::num`. It tests constants such as `MIN`, `MAX`, and `BITS`; APIs including `count_ones`, `count_zeros`, `leading_ones`, `trailing_ones`, `bit_width`, `rotate_*`, `funnel_sh*`, `carryless_mul`, `swap_bytes`, `reverse_bits`, `extract_bits`, `deposit_bits`, endian conversion, checked division, `highest_one`, `lowest_one`, parsing, `pow` variants, `isqrt`, `div_floor`, `div_ceil`, `next_multiple_of`, `is_multiple_of`, `carrying_add`, `borrowing_sub`, `carrying_mul`, `midpoint`, `unbounded_shl`, `unbounded_shr`, and exact division.

## Control Flow
Macro expansion creates a module-local test suite for a concrete unsigned type. Tests combine direct assertions, const/runtime dual assertions through `test_runtime_and_compiletime!`, loops over bit positions, slower exhaustive checks gated away from Miri, and expected panic tests for funnel-shift overflow.

## Dependencies
It depends on helper macros such as `test_runtime_and_compiletime!` and `assert_eq_const_safe!` from the broader coretests harness, plus the parent `num::test_num` helper. It uses `Vec` in stress tests, so the coretest environment supplies allocation.

## Integration Points
The one-line unsigned files invoke this macro. The macro is the authoritative shared behavior contract for all unsigned primitive types in this subset.

## Risks
Because it is macro-generated, one incorrect assumption affects every unsigned type. High-risk areas include const evaluation parity, overflow semantics, target/backend behavior for bit manipulation intrinsics, Miri performance gates, and edge cases around `BITS`, `MAX`, and all-zero/all-one masks.

## Test/Build Signals
Compilation verifies that every tested API is available for every unsigned type. Runtime success confirms value semantics, panic messages for overflow shifts, and heavy stress checks for `isqrt` and bit extraction/deposit outside Miri.
