# Research: sources/rust-clippy/clippy_lints/src/methods/waker_clone_wake.rs

## Purpose
Detects `waker.clone().wake()` and suggests `wake_by_ref()`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving the full expression and receiver.

## Control Flow
The check recognizes a `wake` call whose receiver is a `clone` call on a `Waker`. It emits a direct replacement using the original receiver and `wake_by_ref()`.

## Dependencies
Uses HIR method-call inspection, type/path recognition for `Waker`, snippets, and diagnostics.

## Integration Points
Emits `WAKER_CLONE_WAKE` for candidate wake calls.

## Risks
The lint assumes the clone is only used for waking and can be replaced by by-reference wake semantics. Receiver type checking prevents custom methods from being affected.

## Test/Build Signals
Tests should include `Waker`, custom clone/wake methods, chained receiver contexts, and suggestion applicability.
