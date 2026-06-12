# Research: sources/rust/library/core/src/iter/adapters/intersperse.rs

## Purpose
Implements unstable `Intersperse` and `IntersperseWith`, inserting separator items between adjacent source items.

## Important APIs/data structures
- `Intersperse<I>` stores `started`, a clonable `separator`, optional `next_item`, and `iter`.
- `IntersperseWith<I, G>` stores the same state but calls `G: FnMut() -> I::Item` for each separator.
- Shared helpers `intersperse_size_hint` and `intersperse_fold` implement length estimation and fold sequencing.

## Control flow
- Before the first source item, `next` yields that item directly and sets `started`.
- After starting, `next` alternates between a saved `next_item` and a separator; it only creates a separator after confirming another source item exists.
- `fold` emits a possible first item, then folds remaining source items as separator/item pairs.
- Size hints account for already-started state and a buffered `next_item`.

## Dependencies
- Uses `fmt` only; unlike many other adapters here, it does not implement internal trusted or in-place marker traits in this file.

## Integration points
- Re-exported as unstable `Intersperse` and `IntersperseWith`.
- Created by `Iterator::intersperse` and `Iterator::intersperse_with` feature-gated APIs.

## Risks
- The adapter must not call the separator closure for empty iterators or after the last element.
- `next_item` buffering is required so separators are only produced between two real items; incorrect state transitions cause leading/trailing separators.
- Size hint arithmetic uses saturating and checked operations to avoid overflow.

## Test/build signals
- Tests should cover empty, single-item, multi-item, cloned-separator, generated-separator, partial iteration, and fold behavior.
- Build signal is the `iter_intersperse` unstable feature gate.
