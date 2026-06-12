# Research: sources/rust/library/compiler-builtins/libm/src/math/k_expo2.rs

## Purpose
Private f64 helper for computing `exp(x)/2` near or above overflow-sensitive ranges.

## Important APIs/Data Structures
The API is `k_expo2(x: f64) -> f64`. Constant `K=2043` and `k_ln2`/`scale` split the exponential into a safe reduced exponent and two scaling multiplications.

## Control Flow
The function evaluates `exp(x - K*ln2) * scale * scale`, with `scale` chosen so the product represents `2^(K-1)` while avoiding premature overflow.

## Dependencies
Uses `exp` from the same math module.

## Integration Points
Used by overflow-aware hyperbolic functions through the exported/private exponent helpers.

## Risks
The odd `K` and exact bit construction of `scale` are critical. Changing constants can alter overflow behavior.

## Test/Build Signals
No inline tests. Optional `assert_no_panic` is present.
