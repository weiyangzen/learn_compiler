# Research: sources/rust/library/core/src/iter/sources/repeat_n.rs

## Purpose
This file implements `iter::repeat_n`, a finite iterator that yields one element exactly `count` times while preserving the original stored value for the final yield when possible.

## Important APIs/data structures
- `repeat_n<T: Clone>(element: T, count: usize) -> RepeatN<T>`.
- `RepeatNInner<T>` stores a `NonZero<usize>` count and the element.
- `RepeatN<A>` stores `Option<RepeatNInner<A>>`, using `None` for an empty/exhausted iterator.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, `Default`, `Clone`, and custom `Debug`.

## Control flow
`next` clones the element while more than one item remains, decrements the nonzero count, and returns the original element on the final yield via `take_element`. `advance_by` subtracts from the count or exhausts the iterator and returns the unadvanced residual. `last` returns the stored original element, and `count` returns `len`. Reverse iteration delegates to the forward operations because all yielded values are equivalent.

## Dependencies
The file depends on `fmt`, `FusedIterator`, `TrustedLen`, `num::NonZero`, and `ops::Try` for reverse fold delegation.

## Integration points
`RepeatN` is a more precise and efficient alternative to `repeat(element).take(count)`. Its exact size and trusted length are useful to collection builders, and preserving the original final element matters for non-`Copy` types where clone does not preserve allocation details.

## Risks
Off-by-one errors can duplicate or drop the original element incorrectly. The `NonZero` count encoding makes empty state compact but requires careful subtraction. `TrustedLen` depends on `len` and `size_hint` exactly matching remaining elements after skips and reverse calls.

## Test/build signals
Tests should cover zero count/default empty state, one count, multiple counts with non-`Copy` values, final original preservation, `advance_by` residuals, reverse methods, exact length transitions, and debug output.
