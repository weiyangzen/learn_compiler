# Research: sources/rust/library/core/src/iter/sources/once.rs

## Purpose
This file implements `iter::once`, an iterator that yields exactly one pre-existing value. It is commonly used to adapt a single value into iterator chains.

## Important APIs/data structures
- `once<T>(value: T) -> Once<T>` wraps `Some(value).into_iter()`.
- `Once<T>` stores `crate::option::IntoIter<T>` as its inner iterator.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `TrustedLen`, `FusedIterator`, `Clone`, and `Debug`.

## Control flow
`next` delegates to the inner option iterator and consumes the value at most once. `next_back` delegates to the same one-element storage from the back. `size_hint` and `len` mirror the inner option iterator, returning one before consumption and zero after.

## Dependencies
The file depends on iterator marker traits `FusedIterator` and `TrustedLen`, plus `crate::option::IntoIter` through construction.

## Integration points
`Once` is re-exported by the sources facade and is a building block for `Iterator::chain`, `Extend::extend_one` defaults, and generic APIs that need to treat a single owned item as an iterator.

## Risks
The trusted length contract depends on the inner `Option` iterator always reporting the exact remaining length. Because the stored value may be non-`Clone`, all operations must move it exactly once and avoid accidental duplication.

## Test/build signals
Tests should confirm one value is yielded from either end, subsequent calls are fused, `len`/`size_hint` transition from one to zero, and non-`Copy` values are moved exactly once.
