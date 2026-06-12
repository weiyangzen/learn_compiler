# Research: sources/rust/library/compiler-builtins/libm/src/math/k_expo2f.rs

## Purpose
Private f32 helper for computing `expf(x)/2` in overflow-sensitive ranges.

## Important APIs/Data Structures
The API is `k_expo2f(x: f32) -> f32`. Constant `K=235`, `k_ln2`, and a bit-built `scale` implement exponent splitting.

## Control Flow
It returns `expf(x - K*ln2) * scale * scale`, moving the large exponent into scaling factors.

## Dependencies
Uses `expf`.

## Integration Points
Called by `sinhf.rs` for `|x|` at or above `log(FLT_MAX)`.

## Risks
Correct overflow behavior depends on exact float bit patterns and the chosen `K`. This helper is not a general exponent function.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` applies.
