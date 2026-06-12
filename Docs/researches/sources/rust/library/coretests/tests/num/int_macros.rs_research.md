# Research: sources/rust/library/coretests/tests/num/int_macros.rs

## Purpose
This file defines the shared `int_module!` macro used by signed integer wrapper tests. It generates a large, uniform test suite for signed primitive integer APIs across multiple widths.

## Important APIs and Data Structures
The macro is parameterized as `int_module!($T, $U)`, where `$T` is a signed integer type and `$U` is the same-width unsigned type. It defines `MAX`, `MIN`, and `UMAX`, imports `ParseIntError` and bitwise operator traits, and uses repository macros such as `test_runtime_and_compiletime!` and `assert_eq_const_safe!` for runtime/const assertions.

Generated coverage includes arithmetic and overflow identities, `num::test_num`, bitwise trait methods, `rem_euclid`, `abs`, sign tests, population counts, leading/trailing ones, rotations, byte swaps, endian conversion, checked division, saturating operations, bit isolation and bit index helpers, parsing, radix parsing, power variants, `div_floor`, `div_ceil`, multiples, carrying/borrowing add/sub/mul/mul_add, midpoint, unbounded shifts, and exact division.

## Control Flow
The macro expands into independent `#[test]` functions and `test_runtime_and_compiletime!` blocks. Many tests use fixed representative values, while bit-location and shift tests loop across bit positions. Shift tests compare in-range `unbounded_shl`/`unbounded_shr` with ordinary shifts and out-of-range behavior with zero or sign-filled results.

## Dependencies
The generated code depends on core integer inherent methods, `core::ops` bitwise traits, `std::str::FromStr`, `core::num::ParseIntError`, and `crate::num::test_num`. It also assumes the parent test harness provides const-checking macros.

## Integration Points
Wrapper files such as `i8.rs`, `i16.rs`, `i32.rs`, `i64.rs`, and `i128.rs` instantiate this macro. Changes here affect all signed primitive integer coverage.

## Risks
Because this macro is shared, a bad expectation or type-casting mistake fans out across all signed integer modules. Carrying multiplication expectations are tightly coupled to two's-complement behavior and the paired unsigned type. Const/runtime duplicate checks can expose differences in const evaluation behavior.

## Test/Build Signals
Passing macro-instantiated modules indicate signed integer APIs behave consistently across widths in both runtime and const contexts where those assertions are generated.
