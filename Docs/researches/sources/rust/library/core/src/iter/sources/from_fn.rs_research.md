# Research: sources/rust/library/core/src/iter/sources/from_fn.rs

## Purpose
This file implements `iter::from_fn`, a lightweight way to create an iterator from a closure used directly as `next`.

## Important APIs/data structures
- `from_fn<T, F>(f: F) -> FromFn<F>` where `F: FnMut() -> Option<T>`.
- `FromFn<F>(F)` stores the closure.
- Implements `Iterator<Item = T>` and `Debug`; derives `Clone` when the closure is cloneable.

## Control flow
`Iterator::next` simply calls the stored closure and returns its `Option<T>` result. No additional state is tracked outside the closure.

## Dependencies
Only `fmt` is imported for the `Debug` implementation. Iterator behavior depends on the closure contract supplied by the caller.

## Integration points
`from_fn` is re-exported through `iter/sources.rs` and is used by callers that need custom iterator state without defining a named iterator type. It can model finite, infinite, fused, or non-fused behavior depending on the closure.

## Risks
The adapter deliberately does not implement `FusedIterator` or override `size_hint`, because the closure can return `None` and later return `Some`. Generic code must not infer stronger behavior than ordinary `Iterator`.

## Test/build signals
Tests should cover stateful closures, cloneable closures, debug formatting, default `(0, None)` size hint behavior, and non-fused closure behavior where `Some` can appear after an earlier `None`.
