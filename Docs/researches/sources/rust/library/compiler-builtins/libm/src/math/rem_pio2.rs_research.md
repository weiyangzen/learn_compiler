# Research: sources/rust/library/compiler-builtins/libm/src/math/rem_pio2.rs

## Purpose
Reduces f64 angles by multiples of `pi/2`, returning quadrant count and a two-part remainder.

## Important APIs/Data Structures
Private API is `rem_pio2(x: f64) -> (i32, f64, f64)`. Constants split `pi/2` into high/tail chunks and store `2/pi`.

## Control Flow
Small multiples up to `9*pi/4` use fast direct subtraction unless cancellation requires `medium`. Medium inputs compute rounded `x/(pi/2)` using `TO_INT` and up to three correction rounds. Large finite inputs split `x` into 24-bit chunks and call `rem_pio2_large`.

## Dependencies
Uses `rem_pio2_large`, `i!`, and `force_eval` on x87 cfg.

## Integration Points
Used by f64 trig functions such as `sin` and `sincos`.

## Risks
Argument reduction accuracy dominates trig correctness. Comments note x87 precision issues and tests ignored on `x86_no_sse2`.

## Test/Build Signals
Inline tests cover near-pi and overflow-regression cases.
