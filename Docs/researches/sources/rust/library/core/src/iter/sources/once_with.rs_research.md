# Research: sources/rust/library/core/src/iter/sources/once_with.rs

## Purpose
This file implements `iter::once_with`, a lazy one-element iterator that invokes an `FnOnce` only when the item is requested.

## Important APIs/data structures
- `once_with<A, F: FnOnce() -> A>(make: F) -> OnceWith<F>`.
- `OnceWith<F>` stores `make: Option<F>` so the closure can be taken and called once.
- Implements `Iterator`, `DoubleEndedIterator`, `ExactSizeIterator`, `FusedIterator`, `TrustedLen`, `Clone`, and custom `Debug`.

## Control flow
`next` takes the closure out of the option. If present, it invokes the closure and returns `Some(result)`; if absent, it returns `None`. `next_back` delegates to `next`. Size and length are computed from `self.make.iter()`, so they are one before evaluation and zero after.

## Dependencies
The implementation depends on `fmt`, `FusedIterator`, and `TrustedLen`.

## Integration points
This source is the lazy counterpart to `once` and integrates with iterator chains where constructing the element should be deferred until consumption. Its exact size and trusted length allow efficient collection despite lazy generation.

## Risks
The stored closure is `FnOnce`; accidentally borrowing instead of taking it would either fail to compile or risk multiple calls. Debug intentionally reveals only whether a closure remains, not closure internals. `TrustedLen` is sound only because the option state exactly tracks remaining calls.

## Test/build signals
Tests should confirm laziness, single invocation, front/back consumption equivalence, exact length before and after consumption, fused behavior, and debug output for both `Some` and `None` states.
