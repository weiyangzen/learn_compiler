# Research: sources/rust/library/compiler-builtins/libm/src/math/tanf.rs

## Purpose
This file implements the public `f32` tangent function in radians, using `f64` intermediates for kernel inputs and optimized small multiple reductions.

## Important APIs/Data Structures
The public API is `pub fn tanf(x: f32) -> f32`. Constants `T1_PIO2` through `T4_PIO2` hold small multiples of `pi/2` in double precision. The function depends on `k_tanf` and `rem_pio2f`.

## Control Flow
The function classifies `x` by absolute bit pattern. For `|x| <= pi/4`, tiny values force evaluation then return `x`; otherwise it calls `k_tanf(x64, false)`. For ranges up to `9*pi/4`, it subtracts or adds precomputed multiples of `pi/2` and passes an odd-quadrant boolean. Infinities and NaNs return `x - x`; larger finite values use `rem_pio2f`.

## Dependencies
It uses `core::f64::consts::FRAC_PI_2`, sibling `k_tanf`/`rem_pio2f`, and `force_eval!`.

## Integration Points
This is the `f32` front end for tangent. It shares the kernel contract with architecture/generic math code and provides faster handling for common moderate arguments.

## Risks
Range thresholds are encoded as raw float bit constants; changing them can alter accuracy near quadrant boundaries. The `f64` reductions must preserve enough precision before narrowing to `f32`.

## Test/Build Signals
No local tests are defined. Use libm tangent tests for special values, small inputs, moderate quadrant boundaries, and large argument reduction.
