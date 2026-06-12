# Research: sources/rust/library/core/src/cell/once.rs

## Purpose

`cell/once.rs` implements `core::cell::OnceCell`, a non-thread-safe cell that starts empty and can be initialized once through a shared reference, with reset/extraction only available through ownership or mutable access.

## Important APIs/Data Structures

- `OnceCell<T>` stores `inner: UnsafeCell<Option<T>>`.
- Core APIs include `new`, `get`, `get_mut`, `set`, `get_or_init`, `into_inner`, and `take`.
- Unstable extension APIs include `try_insert`, `get_mut_or_init`, `get_or_try_init`, and `get_mut_or_try_init`.
- Trait impls include `Default`, `Debug`, `Clone`, `PartialEq`, `Eq`, `From<T>`, and an explicit negative `Sync` impl.

## Control Flow

`new` stores `None`. `get` reads the `Option<T>` through `UnsafeCell` and returns an immutable reference when initialized. `get_mut` uses exclusive access and returns a mutable reference to the inner value.

`set` delegates to `try_insert`, mapping success to `Ok(())` and returning the provided value on failure. `try_insert` first calls `get`; if a value already exists it returns the existing reference plus rejected value. Otherwise it writes into the `Option` slot through `UnsafeCell` and returns the inserted reference.

`get_or_init` and `get_or_try_init` use a fast path that returns the existing reference if present. The cold `try_init` path runs the initializer, attempts insertion, and panics on reentrant initialization if insertion loses a race against another initialization from the same thread of control. Mutable variants use exclusive access and call `try_init` only when empty. `into_inner` consumes the cell, while `take` uses `mem::take` behind `&mut self` to move the value out and restore `None`.

## Dependencies

The file depends on `crate::cell::UnsafeCell`, formatting support, and `mem`. It relies on `UnsafeCell<Option<T>>` as the only mutable storage and is re-exported by `cell.rs`.

## Integration Points

`OnceCell` is public as `core::cell::OnceCell` and `std::cell::OnceCell`. It is the single-threaded analogue of `std::sync::OnceLock`. `LazyCell` and user code can model one-time initialization on top of similar invariants, but this file does not depend on `LazyCell`.

## Risks

The file's safety depends on the invariant that `inner` is written at most once through shared references. Reentrant initialization is explicitly detected after running the initializer and converted to a panic, because silently returning an older value could mask inconsistent behavior and some reentrant patterns can approach undefined behavior. Since `OnceCell` is `!Sync`, cross-thread initialization is intentionally unsupported without external synchronization.

## Test/Build Signals

Doctests cover empty and initialized reads, `set` success/failure, lazy initialization, fallible initialization, mutable initialization, `into_inner`, and `take`. Build signals include stable `once_cell` APIs plus feature gates for `once_cell_try_insert`, `once_cell_try`, `once_cell_get_mut`, and const conversion/default support. Runtime tests should include repeated initialization attempts, initializer panic leaving the cell empty, fallible initializer errors preserving emptiness, and reentrant initialization panic.
