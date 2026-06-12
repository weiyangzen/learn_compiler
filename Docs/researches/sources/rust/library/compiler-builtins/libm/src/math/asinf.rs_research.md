# Research: sources/rust/library/compiler-builtins/libm/src/math/asinf.rs

## Purpose

Implements single-precision arcsine over [-1, 1].

## Important APIs/Data Structures

`asinf(x: f32)`, helper `r(z)`, `PIO2`, and f32 rational coefficients.

## Control Flow

Handles |x| >= 1 specially, returns tiny inputs directly to avoid underflow, evaluates a rational approximation below 0.5, and uses the sqrt transform for larger magnitudes before sign restoration.

## Dependencies

Depends on `sqrt::sqrt` for double sqrt and `support::Float` for abs.

## Integration Points

Public f32 arcsine entry used by libm exports.

## Risks

Casting through f64 for sqrt and final f32 rounding affects edge accuracy near +/-1.

## Test/Build Signals

No local tests; compare against reference vectors for endpoint, NaN, small, and midrange cases.
