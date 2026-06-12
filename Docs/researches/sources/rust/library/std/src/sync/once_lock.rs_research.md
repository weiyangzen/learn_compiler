# Research: sources/rust/library/std/src/sync/once_lock.rs

## Purpose

`once_lock.rs` implements `OnceLock<T>`, a thread-safe cell that can be initialized once and then read by shared reference. It is a safe abstraction over `MaybeUninit<T>` coordinated by `Once`.

## Important APIs and Data Structures

- `OnceLock<T>` stores `once: Once`, `value: UnsafeCell<MaybeUninit<T>>`, and `PhantomData<T>`.
- Constructors/accessors: `new`, `get`, `get_mut`, `wait`, `set`, `try_insert`.
- Initialization APIs: `get_or_init`, `get_mut_or_init`, `get_or_try_init`, and `get_mut_or_try_init`.
- Ownership APIs: `into_inner` and `take`.
- Internal helpers: `initialized`, `initialized_mut`, `initialize`, `get_unchecked`, and `get_unchecked_mut`.
- Trait impls include `Send`, `Sync`, unwind-safety, `Default`, `Debug`, `Clone`, `From<T>`, `PartialEq`, `Eq`, and `Drop`.

## Control Flow

`get()` checks `once.is_completed()` and returns a reference only when initialization has completed. `get_or_try_init()` uses `get()` as an acquire fast path, then calls `initialize()` if needed. `initialize()` runs the initializer inside `Once::call_once_force`; on success it writes the value into `MaybeUninit`, and on fallible error it records the error and poisons the underlying `Once` so the cell remains uninitialized and can be retried later.

Mutable-only APIs avoid blocking because `&mut self` proves no other active users exist. `take()` resets the internal `Once` to a new incomplete state before reading the initialized value out, preventing double reads. `Drop` checks mutable initialized state and drops the value if present.

## Dependencies

The file depends on `Once`, `OnceExclusiveState`, `UnsafeCell`, `MaybeUninit`, `PhantomData`, formatting, and unwind-safety traits. It relies on `Once` for synchronization and happens-before ordering.

## Integration Points

`OnceLock` is a public `std::sync` primitive and is used as a building block for lazy initialization patterns. It interacts with `Once` internals through exclusive state inspection and poison forcing, while exposing non-poisoning cell semantics to users.

## Risks

Reentrant initialization is documented as an error and currently may deadlock. Unsafe reads require exact initialized-state tracking. Failed fallible initialization must leave the cell uninitialized and retryable. `Send`/`Sync` bounds are subtle because initialized values can be written by one thread and later dropped by another. `take()` must reset state before moving out the value to avoid double-drop or stale reads.

## Test and Build Signals

Signals include concurrent `get_or_init` single-execution tests, fallible initialization retry tests, panic leaves uninitialized, `wait()` observes values from other threads, `take()`/`into_inner()` move values correctly, trait-bound compile tests, and drop tests for initialized/uninitialized cells.
