# Research: sources/rust/library/compiler-builtins/libm/src/math/sin.rs

## Purpose
Implements f64 sine in radians using reduced-argument kernels.

## Important APIs/Data Structures
Public API is `sin(x: f64) -> f64`. It uses private kernels `k_sin`, `k_cos`, and reducer `rem_pio2`.

## Control Flow
Small `|x| <= pi/4` values return `x` for tiny inputs or call `k_sin`. Inf/NaN returns NaN. Other values are reduced by `rem_pio2`, and quadrant bits select `sin`, `cos`, or negated forms.

## Dependencies
Uses `k_cos`, `k_sin`, `rem_pio2`, and `force_eval`.

## Integration Points
Exported by `mod.rs`; used by Bessel asymptotic implementations.

## Risks
Accuracy depends on `rem_pio2` and kernel assumptions. Tiny branches intentionally force inexact/underflow side effects.

## Test/Build Signals
Inline near-pi test exists and is ignored on `x86_no_sse2`.
