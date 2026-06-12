# Research: sources/rust/library/compiler-builtins/libm/src/math/support/int_traits/narrowing_div.rs

## Purpose
This file implements division of a double-width unsigned integer by a half-width divisor when the quotient is known to fit in the half-width type. It is the inverse operation for widening multiplication.

## Important APIs/Data Structures
`NarrowingDiv` defines `unsafe unchecked_narrowing_div_rem` and safe `checked_narrowing_div_rem`. Primitive implementations cover `u16`, `u32`, `u64`, and `u128`. A recursive implementation covers `u256`. Helper `div_three_digits_by_two` performs normalized three-digit by two-digit division.

## Control Flow
The safe method checks `self.hi() < n`, then calls the unsafe implementation. Primitive paths use native division in the double-width type. The `u256` path normalizes the divisor, splits the dividend, computes high and low quotient digits with `div_three_digits_by_two`, and denormalizes the remainder. The helper estimates a quotient from high limbs and corrects it by at most two decrements.

## Dependencies
It depends on `CastInto`, `DInt`, `HInt`, `Int`, `MinInt`, and `u256` from support. It uses `core::hint::unreachable_unchecked` to encode unsafe precondition failures.

## Integration Points
`modular.rs` relies on this for reduction constants. Wide integer tests verify the inverse relationship against multiplication and remainders.

## Risks
The unsafe method has a strict non-overflow precondition; violating it is UB. The recursive algorithm depends on normalization producing a divisor with no leading zeros and on limb split semantics.

## Test/Build Signals
The local `inverse_mul` test exhaustively checks `u8` inputs via `u16`, and `big/tests.rs` adds `u256` coverage.
