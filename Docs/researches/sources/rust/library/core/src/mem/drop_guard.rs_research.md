# Research: sources/rust/library/core/src/mem/drop_guard.rs

## Purpose

This unstable file implements `mem::DropGuard<T, F>`, a scope guard that owns a value and invokes an `FnOnce(T)` closure when the guard is dropped unless dismissed.

## Important APIs/Data Structures

- `DropGuard<T, F>` stores `inner: ManuallyDrop<T>` and `f: ManuallyDrop<F>` where `F: FnOnce(T)`.
- `DropGuard::new(inner, f)` constructs the guard without registering any extra runtime state.
- `DropGuard::dismiss(guard)` consumes the guard, returns `T`, and drops the closure without invoking it.
- `Deref` and `DerefMut` expose the wrapped value for normal access.
- `Drop` takes both `inner` and `f` from their `ManuallyDrop` wrappers and calls `f(inner)`.
- `Debug` delegates to the wrapped value's `Debug`.

## Control Flow

Normal destruction enters `Drop::drop`, uses unsafe `ManuallyDrop::take` on both fields while the guard is being dropped, then invokes the closure. Dismissal first wraps the entire guard in `ManuallyDrop` so its destructor cannot run, takes out the value, then explicitly drops the stored closure and returns the value. The order in `dismiss` is chosen so a panicking closure destructor still leaves the already-taken value available for unwinding drop.

## Dependencies

The file depends on `fmt::Debug`, `marker::Destruct` for const drop bounds, `mem::ManuallyDrop`, and `ops::{Deref, DerefMut}`. Const impls are gated by `const_convert` and `const_drop_guard`.

## Integration Points

`mem/mod.rs` re-exports `DropGuard` under `drop_guard`. It composes directly with `ManuallyDrop` to avoid double invocation and with Rust's ordinary drop glue through the `Drop` impl. The aliases `ScopeGuard` and `defer` indicate intended discoverability for scope cleanup patterns.

## Risks

The safety of `DropGuard` relies on taking each `ManuallyDrop` field exactly once. Any change to field order, dismissal order, or drop behavior can cause leaks, double drops, or skipped closure cleanup. `DropGuard::dismiss` must keep preventing the guard destructor before moving fields out. A panicking `FnOnce` or closure destructor affects unwinding behavior and should be tested.

## Test/Build Signals

Expected signals include unit/UI tests for drop execution, dismissed guards not invoking closures, mutable deref behavior, panic/unwind cleanup, and const-gated compilation. Miri is useful for detecting double-drop or use-after-move mistakes. Doctests cover basic examples but are not enough for panic paths.
