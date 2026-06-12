# Research: sources/rust/library/core/src/iter/sources/repeat.rs

## Purpose
This file implements `iter::repeat`, an infinite iterator that repeatedly clones one stored element.

## Important APIs/data structures
- `repeat<T: Clone>(elt: T) -> Repeat<T>`.
- `Repeat<A>` stores the source element.
- Implements `Iterator`, `DoubleEndedIterator`, `FusedIterator`, `TrustedLen`, `Clone`, and `Debug`.

## Control flow
`next`, `nth`, `next_back`, and `nth_back` all return `Some(self.element.clone())` regardless of the index. `advance_by` and `advance_back_by` are no-ops that always succeed. `size_hint` returns `(usize::MAX, None)`, and `last`/`count` panic because the iterator is infinite.

## Dependencies
The file depends on `FusedIterator`, `TrustedLen`, and `num::NonZero` for the `advance_by` signatures.

## Integration points
`Repeat` is re-exported as a core iterator source and is commonly paired with finite adapters such as `take`. Its `TrustedLen` implementation uses the convention that `None` as upper bound means more than `usize::MAX` items for an infinite iterator.

## Risks
The infinite nature is the main risk: generic consumers calling `count` or `last` would otherwise loop forever, so these methods panic explicitly. Element cloning can be expensive or have side effects through custom `Clone`, so users wanting generated values should use `repeat_with`.

## Test/build signals
Tests should verify endless front and back production, no-op advancing, infinite size hint, panic behavior for `count` and `last`, and preservation of fused/trusted length expectations when combined with finite adapters.
