# Research: sources/rust/library/core/src/iter/adapters/peekable.rs

## Purpose
Implements `Peekable<I>`, the adapter behind `Iterator::peekable`, supporting lookahead, mutable lookahead, and conditional consumption.

## Important APIs/data structures
- `Peekable<I> { iter, peeked: Option<Option<I::Item>> }` stores either no cached lookup, a cached item, or a cached observed `None`.
- Public methods include `peek`, `peek_mut`, `next_if`, `next_if_eq`, `next_if_map`, and `next_if_map_mut`.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, and `SourceIter`.

## Control flow
- `next` returns and clears `peeked` if present, otherwise delegates to the source.
- `peek`/`peek_mut` fill `peeked` with one source `next` call and then return references to the cached value.
- `next_if` consumes one item, returns it if the predicate matches, or stores it back in `peeked`.
- `next_if_map` and `next_if_map_mut` consume only when mapping succeeds; otherwise they restore a possibly transformed item.
- Reverse iteration consumes from the back, but if only a front-peeked item remains it returns that after the source back is empty.

## Dependencies
- Uses `ControlFlow`, `Try`, `FusedIterator`, `TrustedLen`, and `SourceIter`.

## Integration points
- Re-exported as `Peekable`.
- Created by `Iterator::peekable`.
- Source extraction forwards to the wrapped iterator for in-place paths.

## Risks
- The nested option state is subtle: `Some(None)` means exhaustion was cached by peeking, not that no peek has happened.
- Conditional APIs must restore items on failed predicates/maps and must document panic behavior where consumed items are dropped.
- Reverse folding must restore `peeked` if the inner reverse fold short-circuits before the cached front item is consumed.

## Test/build signals
- Tests should cover repeated peeks, `peek_mut` mutation, conditional methods, cached `None`, reverse traversal, short-circuiting reverse folds, and exact-size/trusted-length behavior.
- Build signal includes feature attributes such as `peekable_next_if_map`.
