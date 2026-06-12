# Research: sources/rust/library/compiler-builtins/libm/src/math/jn.rs

## Purpose
Implements f64 integer-order Bessel functions `jn` and `yn` for arbitrary `i32` order.

## Important APIs/Data Structures
Public APIs are `jn(n: i32, x: f64) -> f64` and `yn(n: i32, x: f64) -> f64`. The key constant is `INVSQRTPI`; most state is local recurrence variables.

## Control Flow
`jn` normalizes negative order and negative input signs, dispatches orders 0 and 1 to `j0`/`j1`, uses forward recurrence when `n < x`, a tiny-x Taylor term for very small `x`, and backward recurrence with continued-fraction normalization otherwise. `yn` validates domain, dispatches base cases, then uses forward recurrence or large-x asymptotics.

## Dependencies
Uses `cos`, `fabs`, `get_high_word`, `get_low_word`, `j0`, `j1`, `log`, `sin`, `sqrt`, `y0`, and `y1`.

## Integration Points
Exported by `mod.rs` as `jn` and `yn`.

## Risks
Backward recurrence can underflow/overflow, so it scales intermediate values. Negative order uses `|n|-1` to avoid `INT_MIN` overflow.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` applies to public APIs.
