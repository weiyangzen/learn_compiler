# Research: sources/rust/library/core/src/iter/sources/repeat_with.rs

## Purpose
This file implements `iter::repeat_with`, an infinite iterator that calls a closure to generate each item instead of cloning a stored element.

## Important APIs/data structures
- `repeat_with<A, F: FnMut() -> A>(repeater: F) -> RepeatWith<F>`.
- `RepeatWith<F>` stores the generator closure and derives `Copy`/`Clone` when the closure supports them.
- Implements `Iterator`, `FusedIterator`, `TrustedLen`, and custom non-exhaustive `Debug`.

## Control flow
`next` invokes the stored closure and wraps the result in `Some`. `size_hint` reports `(usize::MAX, None)`. `try_fold` is overridden with an infinite loop that repeatedly generates an item and only exits through the `Try` short-circuit from the folding closure.

## Dependencies
The implementation depends on `fmt`, `FusedIterator`, `TrustedLen`, and `ops::Try`.

## Integration points
`RepeatWith` is the source for infinite generated sequences, especially when items are not `Clone` or should be produced lazily. It integrates with short-circuiting adapters and finite limiters such as `take`.

## Risks
The iterator is infinite and has no `DoubleEndedIterator` implementation. Non-short-circuiting consumers can run forever. Closure side effects occur exactly once per requested item, so optimized paths such as `try_fold` must preserve call count and order.

## Test/build signals
Tests should confirm repeated closure invocation, mutation capture behavior, finite use through `take`, short-circuiting `try_fold`, infinite size hint, and absence of double-ended behavior.
