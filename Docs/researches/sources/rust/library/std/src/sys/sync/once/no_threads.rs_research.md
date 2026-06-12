# Research: sources/rust/library/std/src/sys/sync/once/no_threads.rs

## Purpose
`once/no_threads.rs` implements one-time initialization for targets without threading. It preserves the public semantics for completion and poisoning using a simple `Cell<State>` with no blocking support.

## Important APIs/Data Structures
- `Once { state: Cell<State> }`.
- `OnceState { poisoned: bool, set_state_to: Cell<State> }`.
- `State` enum values: `Incomplete`, `Poisoned`, `Running`, and `Complete`.
- `CompletionGuard` writes the final state on drop.
- Public methods mirror the threaded backends: `new`, `new_complete`, `is_completed`, `state`, `set_state`, `wait`, and `call`.

## Control Flow
`call()` checks the current state, panics if poisoned and poisoning is not ignored, marks the once as running, runs the initializer, then publishes the requested final state through `CompletionGuard`. If `wait()` observes `Running`, it panics because no other thread can complete the operation.

## Dependencies
- `crate::cell::Cell`.
- `crate::sync::once::OnceExclusiveState`.
- Public `crate::sync::OnceState` wrapper.

## Integration Points
- Selected by `once/mod.rs` for fallback no-thread targets.
- Keeps the same internal API shape used by public once abstractions.

## Risks
- Reentrant initialization on the same once reaches `Running` and panics rather than blocking.
- Selecting this backend for threaded targets would be unsound because `Cell` is not synchronized.

## Test/Build Signals
- Tests should cover success, poisoning, ignore-poisoning call, and running-state panic.
- No-thread builds should require no futex, pthread, or parking symbols.
