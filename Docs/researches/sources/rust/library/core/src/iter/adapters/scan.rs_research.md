# Research: sources/rust/library/core/src/iter/adapters/scan.rs

## Purpose
Implements `Scan<I, St, F>`, the adapter behind `Iterator::scan`, maintaining mutable state while optionally producing mapped items.

## Important APIs/data structures
- `Scan<I, St, F> { iter, f, state }`.
- Closure type receives `(&mut St, I::Item)` and returns `Option<B>`.
- Implements `Iterator`, `SourceIter`, and `InPlaceIterable`.

## Control flow
- `next` pulls one item and calls the closure with mutable state.
- `try_fold` wraps the source fold so `None` stops scanning and `Some` forwards the value to the downstream fold.
- `fold` is generated from `try_fold`.
- Size hint has lower bound zero and source upper bound.

## Dependencies
- Uses `fmt`, `ControlFlow`, `Try`, `NonZero`, `SourceIter`, and `InPlaceIterable`.

## Integration points
- Re-exported as `Scan`.
- Created by `Iterator::scan`.
- Can participate in in-place iterator pipelines when the source supports it.

## Risks
- The state object is user-controlled and may be mutated before a closure returns `None`; fold and next paths must preserve identical state transition order.
- Like `map_while`, this adapter is not marked fused here; later calls can continue polling the source.
- Panics in the closure leave state and source in an unspecified but memory-safe state.

## Test/build signals
- Tests should cover state mutation, early stop, folded traversal, size hints, debug formatting, and in-place marker forwarding.
- Build signal is stable Rust 1.0 iterator API compatibility.
