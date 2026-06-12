# Research: sources/rust/library/std/src/sys/sync/once_box.rs

## Purpose
`once_box.rs` provides an internal helper for lazily allocating pinned heap objects exactly once. It is used by backends that need stable addresses for OS synchronization primitives while preserving const constructors for their Rust wrappers.

## Important APIs/Data Structures
- `OnceBox<T>` stores an atomic raw pointer to `T`.
- `get_unchecked()` returns `Pin<&T>` from the stored pointer.
- `get_or_init(f)` installs a `Pin<Box<T>>` or drops the losing allocation if another thread wins the race.
- `take(&mut self)` extracts the owned `Pin<Box<T>>` when exclusive access is available.
- `Send` and `Sync` impls follow `T`'s bounds.

## Control Flow
`get_or_init` first loads the pointer. If null, it calls the initializer, converts the box to a raw pointer, and tries to CAS it into place. On CAS failure, it reconstructs and drops the newly created box, then returns the winner. `take` swaps the pointer to null through exclusive mutable access and reconstructs the box.

## Dependencies
- `Pin<Box<T>>`, raw pointer atomics, and `null_mut`.
- Acquire/release ordering to publish initialized pinned objects.

## Integration Points
- Used by pthread mutex/condvar and SGX synchronization backends.
- Allows wrappers such as `Mutex::new()` and `Condvar::new()` to remain `const` despite OS primitives requiring runtime allocation.

## Risks
- Raw pointer ownership is split between atomic publication and losing allocations; incorrect reconstruction would leak or double-free.
- `get_unchecked` is unsafe because callers must ensure initialization.
- `take` must only be used with exclusive access and no active waiters/users.

## Test/Build Signals
- Backend tests indirectly exercise concurrent lazy initialization.
- A focused test should race many `get_or_init` callers and ensure exactly one allocation remains reachable.
