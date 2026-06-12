# Research: sources/rust/library/compiler-builtins/libm/src/math/asin.rs

## Purpose

Implements double-precision arcsine over [-1, 1] using FreeBSD/Sun rational approximations.

## Important APIs/Data Structures

`asin(x: f64)`, helper `comp_r(z)`, constants `PIO2_HI/LO`, and rational coefficients `P_S*`/`Q_S*`.

## Control Flow

Handles |x| >= 1 and tiny inputs, uses direct `x + x*R(x^2)` below 0.5, and transforms larger magnitudes through `sqrt((1-|x|)/2)` with high/low pi corrections before restoring sign.

## Dependencies

Depends on `fabs`, word helpers, `sqrt`, and low-word manipulation.

## Integration Points

Public libm `asin` entry; shares kernel ideas with `asinf` but uses f64-specific precision splitting.

## Risks

Boundary values near +/-1, NaN signaling, low-word splitting, and sign restoration are high-risk.

## Test/Build Signals

No local tests; build plus reference tests around +/-0, tiny inputs, +/-1, out-of-domain, and near-1 values are needed.
