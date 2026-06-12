# Research: sources/rust/library/compiler-builtins/libm/src/math/rem_pio2f.rs

## Purpose
Reduces f32 angles by multiples of `pi/2`, returning a quadrant count and f64 remainder.

## Important APIs/Data Structures
Private API is `rem_pio2f(x: f32) -> (i32, f64)`. Constants `TOINT`, `INV_PIO2`, `PIO2_1`, and `PIO2_1T` support medium reduction.

## Control Flow
For `|x| < 2^28*(pi/2)`, computes rounded `n=x*2/pi` and subtracts split `pi/2` terms in f64. Infinity/NaN returns NaN remainder. Large finite values are scaled into a 24-bit chunk and passed to `rem_pio2_large`.

## Dependencies
Uses `rem_pio2_large` and `force_eval` on x87 cfg.

## Integration Points
Used by `sinf.rs` and `sincosf.rs`.

## Risks
Accuracy depends on f64 intermediate precision and correct sign restoration after large reduction.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
