# Research: sources/rust/library/core/src/iter/sources/empty.rs

## Purpose
This file implements `iter::empty`, a zero-length iterator for any item type. It is used when generic code needs an iterator value that yields no elements while still carrying an item type.

## Important APIs/data structures
- `pub const fn empty<T>() -> Empty<T>` constructs the iterator.
- `Empty<T>(PhantomData<fn() -> T>)` stores no value while preserving type information without adding ownership of `T`.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, `Clone`, `Default`, and `Debug`.

## Control flow
`next` and `next_back` always return `None`. `size_hint` always returns `(0, Some(0))`, and `len` returns `0`. Cloning and default construction both create the same phantom marker value.

## Dependencies
The implementation depends on `fmt`, `marker::PhantomData`, and iterator traits `FusedIterator` and `TrustedLen`.

## Integration points
`Empty` is re-exported through `iter/sources.rs` and participates in generic iterator composition such as branches that need to return an iterator but have no elements. Its exact and trusted length properties allow collection code to treat it as known-empty.

## Risks
The main risk is accidentally adding trait bounds to `T`. The manual `Clone` and `Default` impls intentionally avoid requiring `T: Clone` or `T: Default`. `TrustedLen` is sound only because the size hint is exact and permanently zero.

## Test/build signals
Tests should confirm repeated `next`/`next_back` calls return `None`, `len` is zero, `size_hint` is exact, `Clone`/`Default` work for non-`Clone` and non-`Default` item types, and `empty` remains usable in const contexts.
