# Research: sources/rust/library/portable-simd/crates/core_simd/src/iter.rs

## Purpose
This file implements `Sum` and `Product` for SIMD vectors so iterators of vectors can be reduced lane-wise.

## Important APIs/Data Structures
The `impl_traits!` macro implements `core::iter::Sum` and `Product` for owned `Simd<T, N>` items and borrowed `&Simd<T, N>` items. Implemented scalar types include floats, signed integers, unsigned integers, and pointer-sized integers.

## Control Flow
`sum` folds the iterator from `Simd::splat(0 as T)` with `Add::add`. `product` folds from `Simd::splat(1 as T)` with `Mul::mul`. Borrowed variants rely on operator implementations for references.

## Dependencies
It depends on `Simd`, `core::iter::{Sum, Product}`, and arithmetic operators `Add` and `Mul`, which are implemented in the ops module.

## Integration Points
This allows code such as iterator chains in examples and downstream crates to collect lane-wise accumulated vectors using `.sum()` or `.product()`.

## Risks
Integer arithmetic follows SIMD operator wrapping semantics. Floating reductions preserve iterator order but not scalar element reduction semantics; this sums vectors lane-wise rather than reducing lanes inside each vector.

## Test/Build Signals
Iterator-based examples, generic trait tests, and cargo tests covering `Sum`/`Product` validate this file. Compile failures would surface quickly because the implementations rely on ops for both owned and borrowed vectors.
