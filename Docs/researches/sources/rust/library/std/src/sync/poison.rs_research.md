# Research: sources/rust/library/std/src/sync/poison.rs

## Purpose

`poison.rs` defines the poisoning support layer and public namespace for standard poisoning synchronization primitives. It records whether a panic occurred while exclusive access was held and exposes poison-aware result and error types.

## Important APIs and Data Structures

- Re-exports: `Condvar`, `Mutex`, `MutexGuard`, mapped mutex guard, `RwLock`, read/write guards, and mapped RwLock guards.
- `Flag` stores poison state, using `AtomicBool` when `panic = "unwind"`.
- `Guard` records whether the thread was already panicking when the guard was created.
- `PoisonError<T>` carries the associated guard/data from a poisoned operation.
- `TryLockError<T>` has `Poisoned(PoisonError<T>)` and `WouldBlock`.
- Type aliases: `LockResult<T>` and `TryLockResult<Guard>`.
- `map_result()` maps the payload inside a `LockResult` while preserving poison.

## Control Flow

Lock implementations call `Flag::guard()` when acquiring exclusive access. The returned `Guard` captures the thread's initial panicking state. On guard drop, `Flag::done()` compares the initial state with current `thread::panicking()`; if a new panic is in progress, it stores `failed = true`.

Future lock acquisitions call `borrow()` or `guard()` and receive `PoisonError` if `failed` is set. On `panic = "abort"` builds, poison is effectively unobservable and `PoisonError::new` panics because unwinding cannot occur.

## Dependencies

This file depends on `crate::sync::atomic` and `crate::thread` under unwind panic, `crate::error::Error`, formatting traits, and child modules `condvar`, `mutex`, and `rwlock`.

## Integration Points

The poisoning `Mutex`, `RwLock`, and `Condvar` modules use `Flag`, `Guard`, and result aliases. `Condvar` uses `map_result()` for deprecated timeout APIs. Public `std::sync` re-exports route through this module for poisoning primitives, while nonpoison alternatives live in `std::sync::nonpoison`.

## Risks

Poison detection is best effort for lock primitives and depends on unwind behavior. The atomic ordering is relaxed because external lock synchronization provides visibility; changing this without understanding lock interactions could add cost or still fail to add safety. Error types are stable public API, including display messages and conversions.

## Test and Build Signals

Signals include mutex/RwLock poisoning tests, clear/recovery behavior in child modules, panic-abort build compatibility, `TryLockError` conversion and formatting tests, and docs showing recovery through `PoisonError::into_inner`/`get_ref`.
