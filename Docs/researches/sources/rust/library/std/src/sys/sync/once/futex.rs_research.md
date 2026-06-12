# Research: sources/rust/library/std/src/sys/sync/once/futex.rs

## Purpose
`once/futex.rs` implements `std` one-time initialization with a futex-backed state word. It supports poisoning, waiting, and efficient wake-all behavior for futex-capable targets.

## Important APIs/Data Structures
- State constants: `INCOMPLETE`, `POISONED`, `RUNNING`, `COMPLETE`, plus `QUEUED` and `STATE_MASK`.
- `Once { state: Futex }`.
- `OnceState { poisoned: bool, set_state_to: Cell<Primitive> }`.
- `CompletionGuard` stores the final state and wakes waiters on drop.
- Public methods: `new()`, `new_complete()`, `is_completed()`, `state()`, `set_state()`, `wait()`, and `call()`.

## Control Flow
Fast paths load the futex state and return when complete. `call()` CASes incomplete/poisoned state to running, invokes the initializer with a public `OnceState`, and uses `CompletionGuard` to publish complete or poisoned state even on panic. Other threads set the queued bit if needed, wait on the futex, and retry after wake.

## Dependencies
- `crate::sys::futex::{Futex, Primitive, futex_wait, futex_wake_all}`.
- `crate::sync::once::OnceExclusiveState`.
- Atomic ordering and public `crate::sync` once state wrappers.

## Integration Points
- Selected by `once/mod.rs` for futex-capable targets.
- Used by public `std::sync::Once`, `OnceLock`, and related initialization paths through higher layers.

## Risks
- State-bit encoding must keep queued and logical state bits distinct.
- Poisoning transitions must be preserved across panics.
- Wake-all is required when a running initializer finishes with queued waiters; missed wakeups can strand threads.

## Test/Build Signals
- Tests should cover call-once success, poisoning, forced poisoning ignore, wait, and concurrent callers.
- Futex stress tests should validate queued-bit races and wake-all behavior.
