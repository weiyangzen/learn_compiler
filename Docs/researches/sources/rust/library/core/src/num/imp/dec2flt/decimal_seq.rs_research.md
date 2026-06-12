# Research: sources/rust/library/core/src/num/imp/dec2flt/decimal_seq.rs

## Purpose

`decimal_seq.rs` implements the arbitrary-precision decimal digit buffer used by the slow decimal-to-float fallback. It preserves enough decimal digits to decide hard rounding cases that the native fast path and Eisel-Lemire algorithm cannot resolve unambiguously.

## Important APIs and Data Structures

- `DecimalSeq` stores `num_digits`, `decimal_point`, `truncated`, and a fixed `[u8; MAX_DIGITS]` digit buffer.
- `MAX_DIGITS`, `MAX_DIGITS_WITHOUT_OVERFLOW`, and `DECIMAL_POINT_RANGE` bound precision and exponent movement.
- `parse_decimal_seq(&[u8]) -> DecimalSeq` parses a decimal string into the digit sequence.
- `left_shift`, `right_shift`, `round`, and `trim` perform base-10 digit arithmetic for powers of two and final integer rounding.
- `number_of_digits_decimal_left_shift` uses packed tables of powers of five to predict decimal growth.

## Control Flow

Parsing skips leading zeros, consumes integer and fractional digits, adjusts `decimal_point`, trims trailing zeros, applies an optional exponent, and marks the sequence truncated if more than `MAX_DIGITS` significant digits were present. The slow converter repeatedly shifts the sequence right or left by powers of two until it is normalized near `[1/2, 1]`, then shifts to mantissa precision and calls `round`.

## Dependencies

The parser depends on `dec2flt::common::ByteSlice`, `is_8digits`, and byte-slice helpers for fast eight-digit scanning. It is driven by `slow.rs` and does not depend on heap allocation or the project big integer type.

## Integration Points

`slow::parse_long_mantissa` is the main consumer. `parse.rs` performs the initial compact parse, but the slow fallback reparses the original byte string through `parse_decimal_seq` so it can recover all significant digits needed for exact rounding.

## Risks

Incorrect `decimal_point` accounting, trailing-zero trimming, or `truncated` propagation can flip half-even rounding decisions. Shift routines mutate the buffer in place and have tight index bounds, so off-by-one errors can silently change the final mantissa. The large lookup tables are correctness-critical for predicting left-shift digit growth.

## Test and Build Signals

Signals include tests for long decimal strings, trailing zeros, exponent extremes, exact halfway cases, subnormal boundaries, and inputs that exceed `MAX_DIGITS`. Debug assertions in shift and trim paths are useful under coretests, while broad correctness is normally exercised by Rust float-parse test tooling.
