# Research: sources/rust/library/compiler-builtins/libm/src/math/cosf.rs

## Purpose

Implements single-precision cosine with fast paths for small multiples of pi/2.

## Important APIs/Data Structures

`cosf(x: f32) -> f32`, constants `C1_PIO2` through `C4_PIO2`.

## Control Flow

Uses direct kernel evaluation below pi/4, specialized reductions up to about 9pi/4, returns NaN for non-finite inputs, and falls back to `rem_pio2f` plus quadrant dispatch for general inputs.

## Dependencies

Depends on `k_cosf`, `k_sinf`, `rem_pio2f`, and `FRAC_PI_2`.

## Integration Points

Public f32 cosine entry.

## Risks

Special-case reduction thresholds and f64 intermediate constants affect accuracy near quadrant boundaries.

## Test/Build Signals

No local tests; compare against reference values around multiples of pi/2, large arguments, infinity, and NaN.
