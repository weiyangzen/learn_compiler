# Research: sources/rust/library/std/src/sys/thread_local/native/lazy.rs

## Purpose
This file implements native TLS storage for lazily initialized `thread_local!` values. It supports both types that need destruction and types that do not by parameterizing over a destroyed-state marker.

## Important APIs/Data Structures
`DestroyedState` controls destructor registration. The never type implementation means no destroyed state is possible for non-drop values; `()` registers `destroy::<T>`. `Storage<T, D>` stores `MaybeUninit<T>` plus `Cell<State<D>>`, where `State` is `Uninitialized`, `Alive`, or `Destroyed(D)`.

## Control Flow
`get_or_init()` returns the initialized pointer on the fast path or calls `get_or_init_slow()`. The slow path returns null if destroyed, otherwise initializes from a supplied override or initializer closure. It handles recursive initialization by replacing the old value and dropping it after state transition. `destroy()` marks `Destroyed(())` and drops the initialized value.

## Dependencies
It depends on `Cell`, `UnsafeCell`, `MaybeUninit`, `ptr`, and native destructor registration through `sys::thread_local::destructors`.

## Integration Points
`native/mod.rs` uses `LazyStorage<T, ()>` for lazy drop types and `LazyStorage<T, !>` for lazy non-drop types. `LocalKey::initialize_with` uses the optional initializer override path.

## Risks
Recursive initialization is allowed but delicate because old initialized values must be dropped without active references. Destructor registration is skipped for non-drop types, so the type-level `D` choice must match `needs_drop`. Access after destruction returns null for drop types.

## Test/Build Signals
Thread-local macro tests and `LocalKey<Cell<T>>` and `LocalKey<RefCell<T>>` helpers exercise lazy initialization. Native TLS target builds validate the never-type specialization.
