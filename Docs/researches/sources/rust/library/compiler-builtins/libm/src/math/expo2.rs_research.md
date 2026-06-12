# Research: sources/rust/library/compiler-builtins/libm/src/math/expo2.rs

## Purpose

Provides a helper for computing `exp(x)/2` near the double overflow boundary.

## Important APIs/Data Structures

`expo2(x: f64) -> f64` with constant `K = 2043` and precomputed `kln2`.

## Control Flow

Subtracts a large multiple of ln2 from x, computes exp of the reduced value, then multiplies by two scale factors whose product represents `2^(K-1)` without an immediate intermediate overflow.

## Dependencies

Depends on `combine_words` and `exp`.

## Integration Points

Used by large-argument hyperbolic functions through `k_expo2` style paths.

## Risks

Scale construction relies on odd `K` and overflow properties; changing constants can break near-overflow behavior.

## Test/Build Signals

No local tests; signals come from cosh/sinh-like overflow-boundary tests.
