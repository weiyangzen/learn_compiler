# Research: sources/rust/library/compiler-builtins/libm/src/math/rem_pio2_large.rs

## Purpose
Performs high-precision large-argument reduction modulo `pi/2` using 24-bit chunks.

## Important APIs/Data Structures
Private API is `rem_pio2_large(x: &[f64], y: &mut [f64], e0: i32, prec: usize) -> i32`. Key tables are `IPIO2` for `2/pi` chunks, `PIO2` for `pi/2` chunks, and `INIT_JK` for precision-dependent term counts.

## Control Flow
The function aligns `IPIO2` chunks with the input exponent, multiplies chunk arrays, distills the product into 24-bit integer chunks, determines quadrant/sign, recomputes if cancellation removes needed terms, converts chunks back to floats, multiplies by `PIO2`, and compresses into the requested precision output.

## Dependencies
Uses `scalbn`, `floor`, and `i!`.

## Integration Points
Called by `rem_pio2.rs` and `rem_pio2f.rs` for large finite arguments.

## Risks
Array bounds and pointer-width-specific `IPIO2` length are critical. Non-debug builds use unchecked indexing through `i!`.

## Test/Build Signals
No inline tests here; callers have reduction regression tests.
