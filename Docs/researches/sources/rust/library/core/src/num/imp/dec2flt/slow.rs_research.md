# Research: sources/rust/library/core/src/num/imp/dec2flt/slow.rs

## Purpose

`slow.rs` implements the exact fallback for decimal-to-float conversion. It is used when faster algorithms cannot decide rounding, particularly for long inputs and near-halfway cases between adjacent binary floats.

## Important APIs and Data Structures

- `parse_long_mantissa<F: Float>(&[u8]) -> BiasedFp` is the sole exported fallback routine.
- It uses `DecimalSeq` from `decimal_seq.rs` as a fixed-size arbitrary-precision decimal representation.
- Local shift tables (`POWERS`, `MAX_SHIFT`) choose bounded power-of-two shifts.

## Control Flow

The function reparses the original decimal string into `DecimalSeq`, returns zero or infinity for obvious decimal-point extremes, then shifts the decimal right while its decimal point is positive and left while it is at or below zero. It adjusts the binary exponent, handles subnormal minimum exponent constraints, shifts to mantissa precision plus a rounding bit, rounds, fixes carry overflow, computes the biased exponent, removes the hidden bit, and returns `BiasedFp`.

## Dependencies

`slow.rs` depends on `BiasedFp`, `DecimalSeq`, `parse_decimal_seq`, and format constants from `Float`. It is reached from `dec2flt/mod.rs` after Eisel-Lemire returns an error sentinel.

## Integration Points

This is the correctness backstop for `dec2flt::dec2flt`. Its returned `BiasedFp` is packed by the same `biased_fp_to_float` helper used for Eisel-Lemire output, so it must produce identical bit-field conventions.

## Risks

The algorithm mutates the decimal sequence through many shifts, so exponent drift, underflow/overflow thresholds, and half-even rounding all need careful preservation. Hard-coded decimal-point limits (`-324`, `310`) are tuned for binary64 extremes and must still interact correctly with generic `Float` constants.

## Test and Build Signals

Signals include near-halfway parse cases, long decimal strings, smallest subnormals, largest finite values, overflow to infinity, underflow to zero, and cases where Eisel-Lemire deliberately fails. Cross-validation against known-good parse datasets is important because unit tests cover only a small slice.
