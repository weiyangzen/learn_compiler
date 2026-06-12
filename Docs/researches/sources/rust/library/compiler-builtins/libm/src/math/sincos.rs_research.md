# Research: sources/rust/library/compiler-builtins/libm/src/math/sincos.rs

## Purpose
Computes f64 sine and cosine together for a radian input.

## Important APIs/Data Structures
Public API is `sincos(x: f64) -> (f64, f64)`.

## Control Flow
For reduced small inputs, it returns `(x, 1)` for tiny values or calls both kernels. For special values it returns `(NaN, NaN)`. Otherwise it reduces by `rem_pio2`, computes kernel sine/cosine once, and maps them by quadrant.

## Dependencies
Uses `get_high_word`, `k_cos`, `k_sin`, `rem_pio2`, and `force_eval`.

## Integration Points
Exported by `mod.rs`; shares kernels with `sin`.

## Risks
Both outputs depend on a single argument reduction. Tiny and quadrant branches must preserve signs correctly.

## Test/Build Signals
Inline tests cover pi and rotational symmetry with tolerance.
