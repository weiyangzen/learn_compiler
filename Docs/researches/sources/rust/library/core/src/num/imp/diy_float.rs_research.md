# Research: sources/rust/library/core/src/num/imp/diy_float.rs

## Purpose

`diy_float.rs` defines a small internal extended-precision floating representation used by float formatting code. It represents values as `f * 2^e` with a 64-bit significand and signed binary exponent.

## Important APIs and Data Structures

- `Fp { f: u64, e: i16 }` is the custom floating-point type.
- `mul(self, other)` multiplies two `Fp` values and rounds the 128-bit product back to 64 bits.
- `normalize(self)` shifts the significand so its top bit is set.
- `normalize_to(self, e)` shifts the significand to a requested lower exponent.

## Control Flow

Multiplication uses `carrying_mul` to obtain low and high product words, rounds with the top bit of the low word, and adjusts the exponent by 64. Normalization uses `leading_zeros` to shift left and subtract the shift from the exponent. `normalize_to` asserts the target exponent is no larger than the current one and that the left shift does not discard bits.

## Dependencies

The file is standalone in `num::imp` and is only public for tests. `flt2dec::strategy::grisu` is the main listed consumer.

## Integration Points

Grisu uses `Fp` to normalize decoded floats and cached powers of ten before digit generation. Its exponent and rounding conventions must match the assumptions in `grisu.rs`.

## Risks

Overflow, incorrect product rounding, or invalid `normalize_to` shifts would directly affect decimal formatting. The type is intentionally narrow and not a general software floating-point abstraction, so expanding its use without rechecking invariants would be risky.

## Test and Build Signals

Signals include Grisu shortest/exact formatting tests, debug assertions in normalization paths, and coretests that expose `core_private_diy_float`. Boundary products with low word just below or above the rounding bit are useful targeted cases.
