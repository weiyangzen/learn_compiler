# Research: sources/rust/library/portable-simd/crates/test_helpers/src/array.rs

## Purpose
Implements a generic fixed-size array `proptest` strategy for arbitrary const-generic lane counts.

## Important APIs/Data Structures
Defines `UniformArrayStrategy<S, T>` carrying an element strategy and phantom array type, plus `ArrayValueTree<T>` storing per-element value trees and shrinker state.

## Control Flow
`new_tree` creates one value tree per lane using `MaybeUninit`. `current` collects each lane's current value into an array. `simplify` shrinks lanes sequentially and records the last successful lane; `complicate` retries the last shrinker when needed.

## Dependencies
Depends on `proptest::strategy::{Strategy, ValueTree, NewTree}`, `TestRunner`, `MaybeUninit`, and const generics.

## Integration Points
Backs `DefaultStrategy for [T; LANES]`, dynamic swizzle strategies, wasm 128-bit strategies, and most SIMD lane property tests.

## Risks
Unsafe array initialization and `transmute_copy` require all elements to be initialized and ownership handled carefully. Shrinking one lane at a time is simple but may not find globally minimal failing arrays.

## Test/Build Signals
Successful property-test execution across many lane counts is the main signal. Unsafe initialization bugs would likely surface as Miri failures or crashes in generated tests.
