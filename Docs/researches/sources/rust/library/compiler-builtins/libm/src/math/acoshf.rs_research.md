# Research: sources/rust/library/compiler-builtins/libm/src/math/acoshf.rs

## Purpose

Implements single-precision inverse hyperbolic cosine with range-specific formulas mirroring the double implementation but with f32 thresholds.

## Important APIs/Data Structures

The public API is `acoshf(x: f32) -> f32`, with constant `LN2`. It imports `Float` for `SIGN_MASK` and calls `log1pf`, `logf`, and `sqrtf`.

## Control Flow

The function classifies by raw bits. For `|x| < 2`, it uses the `log1p` expression around `x - 1` for accuracy near the lower domain boundary, delegating invalid `x < 1` behavior to called functions. For `2 <= x < 2^12`, it uses `logf(2x - 1/(x + sqrtf(x*x - 1)))`. For very large values, negative large values, and NaNs, it returns `logf(x) + ln2`.

## Dependencies

Dependencies are sibling f32 math functions and the float sign mask. The function is re-exported by the math module, crate root, and `Libm::<f32>::acosh`.

## Integration Points

The operation is selected as `acoshf` by `op.rs` and tested through the same generator and validation paths as other libm functions. Precision policy comes from `BaseName::Acosh`.

## Risks

Accuracy near `1` and branch boundary `2` is sensitive, and the threshold `2^12` is chosen for single-precision overflow/accuracy tradeoffs. Invalid negative inputs depend on downstream NaN behavior from `sqrtf`/`logf`.

## Test/Build Signals

Expected tolerance is four ULP for `Acosh`. Useful runtime signals are MPFR/Musl mismatches around `1`, `2`, large magnitudes, negatives, NaNs, and infinities.
