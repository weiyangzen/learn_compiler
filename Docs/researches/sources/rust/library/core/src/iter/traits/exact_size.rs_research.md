# Research: sources/rust/library/core/src/iter/traits/exact_size.rs

## Purpose
This file defines `ExactSizeIterator`, a safe marker-style iterator trait for iterators whose remaining length is exactly representable as `usize`.

## Important APIs/data structures
- `ExactSizeIterator: Iterator`.
- Default `len` reads `size_hint`, asserts `upper == Some(lower)`, and returns `lower`.
- Unstable `is_empty` returns `self.len() == 0`.
- `ExactSizeIterator for &mut I` forwards `len` and `is_empty` to the underlying iterator.

## Control flow
The default `len` has no iteration side effects; it validates the trait invariant through an assertion on `size_hint`. `is_empty` derives emptiness from `len`. The reference impl simply delegates all behavior.

## Dependencies
This file depends on the base `Iterator` trait and references the unsafe `TrustedLen` marker in documentation to distinguish safe exact-size promises from unsafe guarantees.

## Integration points
Exact-size information powers APIs that need a known remaining length, especially reverse iteration setup and optimized allocation. Many sources and adapters implement this trait when their size hint is exact and cannot overflow `usize`.

## Risks
The trait is safe, so unsafe code cannot rely on `len` correctness. Implementors must ensure `Iterator::size_hint` is exact; otherwise the default `len` will panic or report wrong values if overridden incorrectly. Adapters that can increase length may overflow `usize` and should usually not implement this trait.

## Test/build signals
Tests should verify `len` tracks consumption, default `len` panics for invalid exact-size implementations, `is_empty` matches zero length under the feature gate, and `&mut` iterator references forward exact-size behavior correctly.
