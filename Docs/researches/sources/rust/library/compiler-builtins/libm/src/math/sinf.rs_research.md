# Research: sources/rust/library/compiler-builtins/libm/src/math/sinf.rs

## Purpose
Implements f32 sine in radians.

## Important APIs/Data Structures
Public API is `sinf(x: f32) -> f32`. Constants `S1_PIO2` through `S4_PIO2` support fast medium-range reductions.

## Control Flow
Small values use `k_sinf` or return `x` with side-effect forcing. Inputs up to `9*pi/4` use specialized quadrant reductions with `k_sinf`/`k_cosf`. Inf/NaN returns NaN; larger finite inputs use `rem_pio2f` and quadrant selection.

## Dependencies
Uses `FRAC_PI_2`, `k_cosf`, `k_sinf`, `rem_pio2f`, and `force_eval`.

## Integration Points
Exported by `mod.rs`; used by f32 Bessel asymptotics.

## Risks
The medium-range branch has many sign-specific expressions. Correctness near quadrant boundaries relies on f64 constants.

## Test/Build Signals
No inline tests in this file; `sincosf` has related trig symmetry tests.
