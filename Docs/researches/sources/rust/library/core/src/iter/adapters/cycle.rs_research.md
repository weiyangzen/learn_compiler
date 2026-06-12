# Research: sources/rust/library/core/src/iter/adapters/cycle.rs

## Purpose
This file implements `Cycle<I>`, the stable iterator adapter behind `Iterator::cycle`, repeating a cloneable iterator indefinitely unless the original iterator is empty.

## Important APIs/data structures
`Cycle<I>` stores `orig: I` and current `iter: I`. Its const-unstable constructor clones the input into `orig` and stores the active iterator in `iter`. It implements `Iterator` for `I: Clone + Iterator` and `FusedIterator` for the same bound.

## Control flow
`next` first polls `iter`; if it is exhausted, it resets `iter` to `orig.clone()` and polls again. `size_hint` returns exactly empty for known-empty originals, `(0, None)` for potentially empty originals with zero lower bound, and `(usize::MAX, None)` for definitely non-empty originals to represent an infinite sequence. `try_fold` drains the current iterator, resets, performs one full cycle while detecting whether it was empty, returns if empty, and otherwise loops forever cloning `orig` and folding until the callback short-circuits. `advance_by` skips through the current iterator, then repeatedly resets and advances; if a reset makes no progress, it returns the remaining nonzero count.

## Dependencies
The file depends on `FusedIterator`, `NonZero`, and `Try`, plus const trait support for the constructor. It relies on `Clone` to recreate the original sequence exactly.

## Integration points
`Iterator::cycle` constructs this adapter. It composes with all iterator consumers but is intentionally infinite for non-empty sources, so consumers such as `take`, `nth`, `advance_by`, and short-circuiting folds are the practical integration points.

## Risks
Infinite iteration is the central behavioral risk: non-short-circuiting consumers like `count` or `collect` on a non-empty cycle will not terminate. `Clone` correctness matters; if cloning an iterator does not recreate the intended original state, cycle semantics reflect that iterator's clone behavior. `try_fold` must detect empty originals to avoid an infinite empty loop.

## Test/build signals
Tests should cover empty and non-empty cycles, reset behavior after exhaustion, size hints for known-empty and non-empty sources, `try_fold` short-circuiting, `advance_by` across cycle boundaries, no-progress detection for empty iterators, and fused behavior after an empty cycle returns `None`.
