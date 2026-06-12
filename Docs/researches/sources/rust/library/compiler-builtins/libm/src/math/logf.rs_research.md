# Research: sources/rust/library/compiler-builtins/libm/src/math/logf.rs

## Purpose
Implements f32 natural logarithm.

## Important APIs/Data Structures
Public API is `logf(x: f32) -> f32`. Constants `LN2_HI`, `LN2_LO`, and `LG1..LG4` encode split recombination and polynomial approximation.

## Control Flow
Handles zero, negative, subnormal, infinity, NaN, and one. Subnormals are scaled by `2^25`; normal inputs are reduced to `[sqrt(2)/2, sqrt(2)]`, polynomial terms are evaluated, and the result is recombined with `k*ln2`.

## Dependencies
No explicit imports.

## Integration Points
Exported by `mod.rs`; used by f32 Bessel/gamma and external callers.

## Risks
The reduction constants and bit operations must match f32 representation. Exceptional return expressions intentionally generate infinities or NaNs.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
