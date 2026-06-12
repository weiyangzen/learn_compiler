# Research: sources/rust/library/std/tests/sync/mutex.rs

## Purpose
This file tests `Mutex` behavior for both poison and nonpoison APIs, including locking, try-locking, value accessors, mapped guards, poisoning, drop behavior, unsized data, and nonpoison `with_mut`.

## Important APIs/Data Structures
It uses `Mutex`, `MutexGuard`, `MappedMutexGuard`, `TryLockError`, `Arc`, `AtomicUsize`, `channel`, `panic::catch_unwind`, and the parent `nonpoison_and_poison_unwrap_test!` macro. Helper structs `NonCopy` and `NonCopyNeedsDrop` distinguish move/drop behavior.

## Control Flow
Macro-generated tests run common bodies for poison and nonpoison locks: smoke locking, concurrent increments, `try_lock`, `into_inner`, `get_mut`, `get_cloned`, `set`, `replace`, nested mutexes, unsized `[i32]`, and mapped guard remapping. Poison-only tests create a poisoned mutex by panicking under lock, then check `into_inner`, accessors, `set`, `replace`, `Arc` poisoning, and panics inside guard mapping. The final test checks nonpoison `with_mut` updates and returns a computed value.

## Dependencies
It depends on sync primitives, atomics, threads, panic unwinding for poison tests, and nightly mapped-lock/value-accessor features from the sync root.

## Integration Points
The file links mutex internals to poison tracking, nonpoison APIs, mapped guard projection, lock value accessors, unsized data support, and destructor behavior for replaced values.

## Risks
Poison behavior only works with unwinding. Mapping closures that panic must unlock and poison correctly, which is easy to regress. Value accessor APIs must not leak or double-drop old values.

## Test/Build Signals
Signals include exact final counts, drop counters, poisoned error variants, `TryLockError::Poisoned`, and successful remapping mutations. Panic-strategy cfgs skip unwind-only checks when needed.
