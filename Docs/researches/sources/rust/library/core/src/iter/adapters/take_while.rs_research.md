# Research: sources/rust/library/core/src/iter/adapters/take_while.rs

## Purpose
Implements `TakeWhile<I, P>`, the adapter behind `Iterator::take_while`, yielding source elements while a predicate remains true.

## Important APIs/data structures
- `TakeWhile<I, P> { iter, flag, predicate }`.
- `flag` records that the predicate has failed and iteration is permanently stopped.
- Implements `Iterator`, `FusedIterator`, `TrustedFused`, `SourceIter`, and `InPlaceIterable`.

## Control flow
- `next` returns `None` if `flag` is set; otherwise it tests the next item and either yields it or sets `flag`.
- Size hint is `(0, Some(0))` after the flag is set, otherwise zero lower bound plus source upper bound.
- `try_fold` wraps source folding to stop and set `flag` on the first predicate failure.
- `fold` is generated from `try_fold`.

## Dependencies
- Uses `fmt`, `ControlFlow`, `Try`, fused marker traits, `NonZero`, `SourceIter`, and `InPlaceIterable`.

## Integration points
- Re-exported as `TakeWhile`.
- Created by `Iterator::take_while`.
- Marker traits propagate when the source supports fused/trusted fused/in-place iteration.

## Risks
- The first item failing the predicate is consumed and not yielded; this must match all fold paths.
- Once `flag` is set, no further source polling should occur through this adapter.
- Predicate side effects and panics must maintain memory safety and reasonable state consistency.

## Test/build signals
- Tests should cover immediate stop, all-true, boundary consumption, size hint after stop, fold/try_fold equivalence, and fused behavior.
- Build signal is stable iterator API compatibility.
