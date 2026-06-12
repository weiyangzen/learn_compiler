# Research: sources/rust/library/compiler-builtins/libm/src/math/sincosf.rs

## Purpose
Computes f32 sine and cosine together for a radian input.

## Important APIs/Data Structures
Public API is `sincosf(x: f32) -> (f32, f32)`. Constants `S1PIO2` through `S4PIO2` are small multiples of `pi/2` in f64.

## Control Flow
Small inputs call f32 kernels or return `(x,1)`. Medium ranges up to `9*pi/4` use direct subtraction from precomputed multiples. Large finite inputs call `rem_pio2f`; special values return `(NaN, NaN)`.

## Dependencies
Uses `k_cosf`, `k_sinf`, `rem_pio2f`, and `force_eval`.

## Integration Points
Exported by `mod.rs`; shares logic with `sinf`.

## Risks
Sign handling around `-0` is explicitly noted. Medium-range branches duplicate quadrant logic and are easy to regress.

## Test/Build Signals
Inline rotational symmetry test covers 24 angles.
