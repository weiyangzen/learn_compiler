# Research: sources/rust/library/core/src/iter/adapters/skip_while.rs

## Purpose
Implements `SkipWhile<I, P>`, the adapter behind `Iterator::skip_while`, dropping source elements while a predicate returns `true` and yielding the rest.

## Important APIs/data structures
- `SkipWhile<I, P> { iter, flag, predicate }`.
- `flag` records that the first non-skipped item has been found.
- Implements `Iterator`, `FusedIterator`, `TrustedFused`, `SourceIter`, and `InPlaceIterable`.

## Control flow
- `next` uses `iter.find` with a closure that flips `flag` once the predicate is false.
- `try_fold` and `fold` call `next` once if still skipping, then delegate directly to the source once `flag` is set.
- Size hint uses zero lower bound and source upper bound.

## Dependencies
- Uses `fmt`, `Try`, iterator fused markers, `NonZero`, `SourceIter`, and `InPlaceIterable`.

## Integration points
- Re-exported as `SkipWhile`.
- Created by `Iterator::skip_while`.
- After the boundary is found, downstream folds can use the source iterator's native fold implementation.

## Risks
- The boundary item must be yielded, not discarded, when the predicate first returns false.
- Predicate side effects occur only until the boundary is found; later items bypass the predicate.
- If the predicate panics, `flag` may not reflect a completed boundary transition, but memory safety must hold.

## Test/build signals
- Tests should cover empty sources, all-skipped sources, first-item boundary, fold and try_fold equivalence, fused behavior, and debug formatting.
- Build signal is stable iterator API plus in-place marker propagation.
