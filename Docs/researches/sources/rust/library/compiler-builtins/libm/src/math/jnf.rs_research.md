# Research: sources/rust/library/compiler-builtins/libm/src/math/jnf.rs

## Purpose
Implements f32 integer-order Bessel functions `jnf` and `ynf`.

## Important APIs/Data Structures
Public APIs are `jnf(n: i32, x: f32) -> f32` and `ynf(n: i32, x: f32) -> f32`. Local recurrence variables track adjacent Bessel values, signs, and continued-fraction terms.

## Control Flow
`jnf` handles NaN, negative order/sign rules, base orders, zero/inf, forward recurrence when `n < x`, tiny-x Taylor approximation, and backward recurrence with scaling. `ynf` handles NaN, negative domain, infinity, base orders, then forward recurrence until the requested order or `-inf`.

## Dependencies
Uses `fabsf`, `j0f`, `j1f`, `logf`, `y0f`, and `y1f`.

## Integration Points
Exported by `mod.rs`; complements the f64 `jn.rs` implementation.

## Risks
The tiny-x branch deliberately caps high orders to underflow. Recurrence stability depends on the `n < x` split and continued-fraction threshold.

## Test/Build Signals
No inline tests. APIs are optionally `no_panic`.
