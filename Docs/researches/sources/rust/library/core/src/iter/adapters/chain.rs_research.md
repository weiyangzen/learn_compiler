# Research: sources/rust/library/core/src/iter/adapters/chain.rs

## Purpose
This file implements the stable iterator `Chain<A, B>` and free `iter::chain` function, linking two iterators into one logical sequence that yields all items from the first and then all items from the second.

## Important APIs/data structures
`Chain<A, B>` stores `a: Option<A>` and `b: Option<B>`. The options fuse exhausted sides and may benefit from niche layout. `chain(a, b)` converts both arguments through `IntoIterator`. Implementations cover `Iterator`, `DoubleEndedIterator`, `FusedIterator`, unsafe `TrustedLen`, and `Default`. Helper `and_then_or_clear` calls an operation on an optional iterator and clears it when the operation returns `None`.

## Control flow
Forward `next` tries `a` first and clears it when exhausted, then falls through to `b`. Reverse `next_back` mirrors that by trying `b` first. `try_fold` fully folds `a`, clears it, then folds `b`; `try_rfold` does the reverse. `advance_by`, `nth`, `advance_back_by`, and `nth_back` consume from the active side and carry any remaining skip count into the other side. `last` must evaluate `a` before `b` to preserve side effects while returning `b`'s last item if present.

## Dependencies
The file depends on `FusedIterator`, `TrustedLen`, `NonZero`, and `Try`. It uses `#[rustc_inherit_overflow_checks]` for count arithmetic and stable/unstable trait-marker attributes.

## Integration points
`Iterator::chain` and `core::iter::chain` construct this adapter. It composes with all iterator consumers, double-ended iteration when both inputs are double-ended, fused iteration only when both inputs are fused, and trusted length only when both inputs accurately report trusted length.

## Risks
State transitions are subtle when forward and backward iteration are mixed; either side may become `None`. Clearing the wrong side or fusing `b` too aggressively could skip items or repeatedly poll an exhausted iterator in ways that affect side effects. Count addition can overflow in checked contexts, so inherited overflow behavior matters.

## Test/build signals
Tests should cover ordinary chaining, empty first/second iterators, mixed `next` and `next_back`, `nth`/`nth_back`, `advance_by` remainder values, `try_fold` short-circuit behavior, `last` side-effect order, size hints, fused behavior, trusted length assumptions, and default construction.
