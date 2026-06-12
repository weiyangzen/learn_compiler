# Research: sources/rust/library/core/src/iter/sources/successors.rs

## Purpose
This file implements `iter::successors`, an iterator that starts from an optional first item and computes each following item from a closure applied to the previous item.

## Important APIs/data structures
- `successors<T, F>(first: Option<T>, succ: F) -> Successors<T, F>` where `F: FnMut(&T) -> Option<T>`.
- `Successors<T, F>` stores `next: Option<T>` and the successor closure.
- Implements `Iterator`, `FusedIterator`, `Clone`, and `Debug` when appropriate.

## Control flow
`next` takes the stored item. If it is `None`, iteration ends. If it is `Some(item)`, the closure is called with `&item` to compute and store the next item, then the current item is returned. `size_hint` reports at least one remaining item when `next` is `Some`, otherwise exact zero.

## Dependencies
The file depends on `fmt` and `FusedIterator`.

## Integration points
This source provides a named, cloneable alternative to building the same pattern with `from_fn`. It is useful for recurrence-like sequences and integrates as a fused iterator because once the state becomes `None`, the closure is no longer called.

## Risks
The successor closure can create infinite sequences, so consumers must limit if needed. Because the closure borrows the current item before it is returned, changing evaluation order could affect borrow checking or side effects. The lower size hint is only one for nonempty state because future length is unknown.

## Test/build signals
Tests should cover empty initial state, finite checked recurrences, infinite recurrence with `take`, fused behavior after `None`, cloning when `T`/`F` support it, and debug output exposing the next pending item.
