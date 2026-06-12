# Research: sources/rust/library/compiler-builtins/libm/src/math/log1pf.rs

## Purpose
Implements f32 `log(1+x)` with cancellation-aware behavior.

## Important APIs/Data Structures
Public API is `log1pf(x: f32) -> f32`. Constants include split `ln2` and four polynomial coefficients.

## Control Flow
Handles `x <= -1`, tiny values, infinity/NaN, and direct small intervals. For other inputs it computes rounded `u=1+x`, correction `c/u`, reduces `u` into the primary interval, evaluates the polynomial, and recombines.

## Dependencies
Uses `force_eval` for underflow/inexact side-effect preservation.

## Integration Points
Exported by `mod.rs` as `log1pf`.

## Risks
The comment says `log1p(-1)=+inf`, but the expression `x/0.0` returns negative infinity for `x=-1`; future edits should preserve actual behavior. Bit thresholds are precision-sensitive.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
