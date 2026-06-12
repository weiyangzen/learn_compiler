# Research: sources/rust/library/portable-simd/crates/core_simd/tests/swizzle.rs

## Purpose
Tests compile-time swizzle and lane permutation helpers on fixed example vectors.

## Important APIs/Data Structures
Uses `Simd`, the `Swizzle` trait, a local `Index` type with `const INDEX` arrays for output lengths 4 and 2, plus methods `reverse`, `rotate_elements_left`, `rotate_elements_right`, `shift_elements_left`, `shift_elements_right`, `interleave`, and `deinterleave`.

## Control Flow
Individual tests construct small integer vectors, apply one permutation family, and assert exact output arrays. The interleave tests also round-trip through `deinterleave`, including the one-lane regression case noted by comment.

## Dependencies
Depends on `core_simd::simd::{Simd, Swizzle}`, portable SIMD, and optional wasm browser test attributes.

## Integration Points
Validates high-level lane rearrangement APIs used by algorithms that need compile-time known shuffles, rotations, shifts, and interleaving.

## Risks
The tests are example-based rather than exhaustive over all indices and lane counts. Const-generic output length behavior in `Swizzle` is a key compatibility point, especially when one index type implements multiple output sizes.

## Test/Build Signals
Passing confirms representative swizzle families produce exact expected lane ordering, including one-lane interleave/deinterleave behavior.
