# Research: sources/rust/library/std/src/sync/once.rs

## Purpose

`once.rs` exposes the standard one-time initialization primitive. `Once` runs one closure successfully at most once, coordinates concurrent callers, propagates or bypasses poisoning, and provides wait APIs for completion.

## Important APIs and Data Structures

- `Once` wraps platform `sys::Once`.
- `OnceState` wraps `sys::OnceState` and reports whether the once was poisoned.
- `OnceExclusiveState` is an internal enum with `Incomplete`, `Poisoned`, and `Complete`.
- `ONCE_INIT` is the deprecated static initializer alias for `Once::new()`.
- Public methods: `new`, `call_once`, `call_once_force`, `is_completed`, `wait`, and `wait_force`.
- Internal methods: `new_complete`, `state`, and `set_state`.
- `OnceState::is_poisoned()` and internal `OnceState::poison()`.

## Control Flow

`call_once()` first checks the platform fast path with `is_completed()`. If incomplete, it stores the `FnOnce` in an `Option` and delegates to `sys::Once::call` with force set to false. A panic during initialization poisons the `Once`, causing later non-force calls to panic.

`call_once_force()` also fast-paths completed state, then delegates with force set to true and passes a `OnceState` to the closure. A successful forced call clears poison by completing the once. `wait()` blocks until completion and respects poisoning; `wait_force()` blocks while ignoring poisoning. Mutable `state` and `set_state` are used by higher-level primitives that have exclusive access.

## Dependencies

This file depends on `crate::sys::sync::Once` and `OnceState`, formatting, and unwind-safety marker traits. The memory ordering and blocking details are implemented by the platform `sys` layer.

## Integration Points

`Once` is a public `std::sync` primitive and also underpins `OnceLock` and `LazyLock`-style initialization. `OnceExclusiveState` is used by `OnceLock` to inspect/reset state under mutable access.

## Risks

Recursive calls on the same `Once` are unspecified and may deadlock or panic. Poison behavior is compatibility-sensitive: `call_once` must not silently skip panics, while force paths must allow recovery. The fast path must preserve the documented happens-before relation between initialization writes and later callers.

## Test and Build Signals

Signals include single-execution under concurrency, poisoning and force-recovery tests, wait/wait_force behavior, `is_completed` transitions, recursive-call handling expectations, and docs for stable `Once` examples.
