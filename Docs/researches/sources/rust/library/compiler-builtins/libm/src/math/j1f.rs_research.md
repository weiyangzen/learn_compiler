# Research: sources/rust/library/compiler-builtins/libm/src/math/j1f.rs

## Purpose
Implements f32 first-order Bessel functions `j1f` and `y1f`, adapted from fdlibm single-precision formulas.

## Important APIs/Data Structures
Public APIs are `j1f(x: f32) -> f32` and `y1f(x: f32) -> f32`. Private helpers `common`, `ponef`, and `qonef` use coefficient tables `PR*`, `PS*`, `QR*`, and `QS*`.

## Control Flow
`j1f` handles NaN/inf, tracks sign for odd symmetry, uses rational approximation below 2, and asymptotic common code above 2. `y1f` handles zero, negative, and infinity cases, then chooses tiny `-2/pi/x`, rational/log approximation, or asymptotic path.

## Dependencies
Uses `cosf`, `fabsf`, `logf`, `sinf`, and `sqrtf`.

## Integration Points
Exported by `mod.rs`; `jnf.rs` depends on `j1f` and `y1f`.

## Risks
Accuracy depends on range thresholds and phase-cancellation handling. Single precision increases sensitivity near zeros and tiny arguments.

## Test/Build Signals
Contains an inline `tests` module. Functions are optionally annotated with `assert_no_panic`.
