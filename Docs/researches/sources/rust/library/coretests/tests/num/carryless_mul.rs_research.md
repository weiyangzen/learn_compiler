# Research: sources/rust/library/coretests/tests/num/carryless_mul.rs

## Purpose
`carryless_mul.rs` tests carry-less multiplication methods on unsigned integer primitives.

## Important APIs/Data Structures
- `<uN>::carryless_mul(lhs, rhs)` returns the low half of polynomial multiplication over GF(2).
- `<uN>::widening_carryless_mul(lhs, rhs)` returns a double-width product.
- `<uN>::carrying_carryless_mul(lhs, rhs, carry)` returns low and high halves while incorporating a carry input.
- `assert_eq_const_safe!` verifies both runtime and const-friendly behavior.

## Control Flow
The file contains focused tests for `u128`, `u64`, `u32`, `u16`, and `u8` low-half multiplication, then widening multiplication for `u8` through `u64`, and carrying multiplication for `u8` through `u128`. Inputs include zero, one, high-bit shifts, alternating bit patterns, and values designed to exercise truncation and high-half extraction.

## Dependencies
- Depends on unsigned primitive inherent methods and the coretests `assert_eq_const_safe!` macro.
- Uses only constant expressions and primitive literals.

## Integration Points
- Guards numeric primitive APIs that may be used by cryptographic, checksum, and polynomial arithmetic code.
- Const-safe assertions ensure these operations are available in compile-time contexts as well as runtime.

## Risks
- Expected values are exact bit patterns; endian or high/low-half mistakes surface immediately.
- `carrying_carryless_mul` has subtle XOR-style carry semantics, so tests include carry values that cancel low halves.
- Wide integer literals must remain within their target type widths.

## Test/Build Signals
- Passing indicates carry-less multiply variants produce stable bit-exact results across unsigned widths.
- Compile failures would indicate const-safety or method availability regressions.
