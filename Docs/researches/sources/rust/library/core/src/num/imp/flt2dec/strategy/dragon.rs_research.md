# Research: sources/rust/library/core/src/num/imp/flt2dec/strategy/dragon.rs

## Purpose

`dragon.rs` implements the exact Dragon-family digit-generation strategy for float-to-decimal formatting. It is slower than Grisu but serves as the reliable path for shortest, exact, and fixed formatting.

## Important APIs and Data Structures

- `format_shortest(&Decoded, &mut [MaybeUninit<u8>]) -> (&[u8], i16)` generates shortest digits.
- `format_exact(&Decoded, &mut [MaybeUninit<u8>], limit: i16) -> (&[u8], i16)` generates exact/fixed digits.
- `mul_pow10`, `div_2pow10`, and `div_rem_upto_16` support big-integer scaling and digit extraction.
- Static powers of 5 and powers of 10 feed `Big32x40` arithmetic.

## Control Flow

Shortest mode estimates decimal scale, builds `mant`, `minus`, `plus`, and `scale` big integers, fixes the initial scale, repeatedly extracts digits by subtracting cached multiples of scale, and stops when lower or upper rounding conditions are met. Exact mode scales `mant / scale`, shortens the output length for fixed limits, emits digits until the requested length or zero remainder, then performs half-even rounding.

## Dependencies

The strategy depends on `flt2dec::estimator`, `Decoded`, `MAX_SIG_DIGITS`, `round_up`, `MaybeUninit`, and `num::imp::bignum::{Big32x40, Digit32}`. It is called directly by `flt2dec` users and by `grisu.rs` as fallback.

## Integration Points

`grisu::format_shortest` and `grisu::format_exact` fall back to Dragon when their optimistic paths cannot prove correctness. High-level formatting functions in `flt2dec/mod.rs` accept Dragon functions as closures as well.

## Risks

The code relies on fixed-size big integers being large enough for all supported finite floats. Scale estimation, inclusive/exclusive interval checks, and half-even rounding are all correctness-sensitive. Buffer length and `limit` interactions in exact mode are a common source of double-rounding risk.

## Test and Build Signals

Signals include all `coretests::num::flt2dec` cases, especially Grisu fallback cases, shortest uniqueness, exact/fixed precision, subnormals, powers of ten, and half-even ties. Debug assertions around mantissa intervals and buffer lengths help catch misuse.
