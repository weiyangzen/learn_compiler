# Research: sources/rust/library/core/src/iter/sources/from_coroutine.rs

## Purpose
This unstable source adapter turns a coroutine whose return type is `()` into an iterator over its yielded values. It is the runtime implementation used by coroutine-backed iteration.

## Important APIs/data structures
- `from_coroutine<G: Coroutine<Return = ()> + Unpin>(G) -> FromCoroutine<G>` constructs the adapter.
- `FromCoroutine<G>(G)` stores the coroutine.
- The `Iterator` impl has `Item = G::Yield`.
- `Debug` prints only the adapter name, hiding coroutine internals.

## Control flow
Each `next` pins the stored coroutine mutably and resumes it with `()`. `CoroutineState::Yielded(value)` maps to `Some(value)`, while `CoroutineState::Complete(())` maps to `None`.

## Dependencies
The file depends on `fmt`, `ops::{Coroutine, CoroutineState}`, and `pin::Pin`. It requires `Unpin` because it creates a `Pin<&mut G>` from the stored field.

## Integration points
The item is re-exported from `iter/sources.rs` behind `iter_from_coroutine`. The generator macro source can lower to this adapter, making it part of the path from coroutine syntax to the normal `Iterator` trait.

## Risks
The feature is unstable because coroutines are unstable. Correctness depends on coroutine resume semantics and the `Return = ()` contract; other return values cannot be represented by `Iterator::next`. Repeated `next` after completion relies on coroutine behavior and does not declare `FusedIterator`.

## Test/build signals
Feature-gated compile tests should verify yielded values collect in order, completion returns `None`, `Clone` is available when the coroutine is cloneable, and the adapter cannot be used without the required unstable features and `Unpin` bound.
