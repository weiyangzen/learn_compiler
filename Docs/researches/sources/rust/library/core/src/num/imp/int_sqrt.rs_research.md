# Research: sources/rust/library/core/src/num/imp/int_sqrt.rs

## Purpose

`int_sqrt.rs` implements integer square root for primitive integer types using a Karatsuba-style algorithm. Signed public callers are expected to reject negative values before calling the unsigned implementations.

## Important APIs and Data Structures

- `u8`, `u16`, `u32`, `u64`, and `u128` compute integer square roots.
- `U8_ISQRT_WITH_REMAINDER` is a 256-entry const lookup table for the base case.
- Macros `unsigned_fn`, `first_stage`, `middle_stage`, and `last_stage` generate width-specific algorithms.
- `panic_for_negative_argument()` centralizes the signed error path.

## Control Flow

For `u8`, the function performs a table lookup. Wider functions recurse to the half-width helper when possible; otherwise they normalize the input with an even leading-zero shift, run staged Karatsuba square-root refinement from high bits to full width, then denormalize the result. Middle stages compute quotient/remainder updates and correct overestimates.

## Dependencies

The file uses primitive integer operations and `crate::hint::assert_unchecked` to tell the optimizer stage roots are nonzero. It has no external table dependencies beyond its generated `u8` base table.

## Integration Points

These helpers back primitive integer `isqrt` APIs inside `crate::num`. The panic function is shared so every primitive method does not instantiate its own cold panic body.

## Risks

The algorithm relies on nonzero and normalization invariants before divisions. Incorrect `assert_unchecked` assumptions, odd normalization shifts, or stage correction logic could cause wrong roots or undefined behavior. Signed callers must keep the negative-input check outside this file.

## Test and Build Signals

Signals include exhaustive `u8` and targeted boundary tests around perfect squares, one less/one more than squares, maximum values for each width, const-evaluation tests, and signed negative panic tests through public APIs.
