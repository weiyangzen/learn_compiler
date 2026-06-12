# Research: sources/rust/library/compiler-builtins/libm/src/math/atanh.rs

## Purpose

Implements double-precision inverse hyperbolic tangent.

## Important APIs/Data Structures

`atanh(x: f64)` using `log1p`.

## Control Flow

Extracts sign and absolute value, uses a small-magnitude stable formula below 0.5, forces underflow/inexact for tiny subnormals, and uses an overflow-avoiding `log1p(2*y/(1-y))` form otherwise.

## Dependencies

Depends on `log1p` and `force_eval!`.

## Integration Points

Public f64 atanh entry.

## Risks

Domain edges at |x| >= 1 intentionally flow through log division behavior; tiny and near-one values are sensitive.

## Test/Build Signals

No local tests; reference checks should include +/-0, tiny, +/-0.5, near +/-1, out-of-domain, infinities, and NaNs.
