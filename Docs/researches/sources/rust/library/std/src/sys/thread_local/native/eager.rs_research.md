# Research: sources/rust/library/std/src/sys/thread_local/native/eager.rs

## Purpose
This file implements native TLS storage for const-initialized values that need `Drop`. It tracks whether an eager per-thread value is initial, alive, or destroyed and registers a destructor on first access.

## Important APIs/Data Structures
`Storage<T>` contains `UnsafeCell<T>` and a `Cell<State>`. `State` has `Initial`, `Alive`, and `Destroyed`. The main API is `Storage::new(val)` and unsafe `Storage::get()`.

## Control Flow
`get()` returns the value pointer if alive, returns null if destroyed, or calls `initialize()` if initial. `initialize()` registers `destroy::<T>` in the native destructor list and marks the state alive. `destroy()` marks the storage destroyed before dropping the value in place.

## Dependencies
It depends on `Cell`, `UnsafeCell`, pointer helpers, `drop_in_place`, and `sys::thread_local::{abort_on_dtor_unwind, destructors}`.

## Integration Points
`native/mod.rs` uses `EagerStorage<T>` when `thread_local!` has a `const` initializer and `T` needs drop. `LocalKey::try_with` sees a null pointer after destruction and returns `AccessError`.

## Risks
The unsafe `get()` contract requires the storage to outlive TLS destruction. State must be set to `Destroyed` before running `Drop` to prevent reentrant access from observing a valid mutable drop target. Panicking destructors abort.

## Test/Build Signals
Coverage comes from `thread_local!` tests involving const initializers and drop types on native TLS targets. Build cfg `target_thread_local` must select this through `native/mod.rs`.
