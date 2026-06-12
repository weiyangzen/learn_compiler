# Research: sources/rust/library/core/src/num/imp/bignum.rs

## Purpose

This file implements a private, stack-allocated arbitrary-precision unsigned integer used by decimal-to-float and float-to-decimal conversion internals. It avoids heap allocation by using fixed-size digit arrays and is exposed only under a hidden unstable testing feature.

## Important APIs/Data Structures

- `pub trait FullOps` defines digit-level full-width arithmetic:
  - `full_mul_add(self, other, other2, carry)` returns a carry and low digit for multiply-add.
  - `full_div_rem(self, other, borrow)` returns quotient and remainder for a borrowed wide division step.
- `impl_full_ops!` implements `FullOps` for `u8`, `u16`, `u32`, and `u64`, using carrying arithmetic and a wider integer type for division.
- `SMALL_POW5` stores the largest single-digit powers of five for `u8`, `u16`, and `u32` sized digit families.
- `define_bignum!` generates a fixed-size bignum type with `size` and `base: [$ty; $n]`.
- The primary production type is `pub type Digit32 = u32` plus `Big32x40`, a 40-digit `u32` bignum with up to 1,280 bits.
- A hidden `tests` module defines `Big8x3` for compact testing.

## Control Flow

Constructors initialize little-endian digit arrays from one digit or a `u64`. Operations mutate in place and return `&mut self` for chaining. `add` and `add_small` propagate carry through digits; `sub` uses two's-complement-style carrying addition of `!other` and asserts that no final borrow remains; `mul_small` and `mul_digits` perform schoolbook multiplication; `mul_pow2` shifts by whole digits and remaining bits with assertions that capacity is sufficient; `mul_pow5` repeatedly multiplies by the largest fitting power of five before applying the remainder; `div_rem_small` walks digits from most-significant to least using `FullOps::full_div_rem`.

Comparison implementations compare full backing arrays up to the maximum active size in reverse digit order. `bit_length` finds the most significant non-zero digit and combines its index with `ilog2`. `Debug` prints hexadecimal digits from most significant to least, padding lower digits.

## Dependencies

- Uses primitive carrying arithmetic methods such as `carrying_add`, `carrying_mul`, and `carrying_mul_add`.
- Uses `crate::{cmp, iter}` inside generated methods for max sizing and zipped digit iteration.
- Uses `crate::num::imp::bignum::FullOps` and `SMALL_POW5` from within macro-generated code.
- Implements `crate::cmp`, `crate::clone`, and `crate::fmt` traits without depending on allocation.
- The module is hidden and unstable under `core_private_bignum`, with public visibility mainly for core tests.

## Integration Points

`Big32x40` is designed for `dec2flt` and `flt2dec`, where exact intermediate integer arithmetic is required for decimal conversion and round-tripping finite `f64` values. The stack-only design allows use in `core` without allocator support. Its digit representation is little-endian base `2^W`, which conversion algorithms can inspect through `digits`, `get_bit`, and `bit_length`.

## Risks

- All operations assume the chosen fixed capacity is large enough; overflows panic or trip assertions rather than reallocating.
- `size` may not shrink after some operations, so stale high zero digits can remain in the active range and must be handled correctly by comparisons and `digits`.
- `get_bit` indexes directly into `base[d]` with no explicit bounds check beyond Rust indexing; callers must request in-range bits.
- `mul_pow2` and `mul_digits` are sensitive to capacity assertions and temporary result sizes.
- `SMALL_POW5` indexing depends on digit type size trailing zeros; adding unsupported digit sizes without updating the table would be wrong.
- Performance can degrade if large bignums are copied frequently, which is why generated types intentionally are not `Copy`.

## Test/Build Signals

The hidden `Big8x3` type is a signal that unit tests exercise arithmetic on small fixed capacities. Useful tests should cover carry propagation, borrow behavior, multiplication by digits and digit slices, power-of-two and power-of-five scaling, division remainder correctness, ordering with non-shrinking sizes, zero bit length, debug formatting, and overflow/panic paths. Integration tests should include `dec2flt` and `flt2dec` round-trip coverage for difficult decimal inputs near `f32`/`f64` rounding boundaries.
