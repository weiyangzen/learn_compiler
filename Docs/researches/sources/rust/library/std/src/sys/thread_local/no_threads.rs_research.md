# Research: sources/rust/library/std/src/sys/thread_local/no_threads.rs

## Purpose
This file implements `thread_local!` support for targets that effectively have no threads. It stores values in ordinary statics rather than true TLS and provides simplified eager, lazy, and local-pointer storage.

## Important APIs/Data Structures
The module defines `thread_local_inner!`, `EagerStorage<T>`, `LazyStorage<T>`, `State` (`Initial`, `Alive`, `Destroying`), `local_pointer!`, and `LocalPointer`. The storage types are marked `Sync` because there is no concurrent access on these targets.

## Control Flow
Const declarations expand to an `EagerStorage` static and return a reference to its value. Lazy declarations expand to a `LazyStorage` static whose `get()` initializes on demand. `initialize()` can replace an already initialized value after reentrant initialization and guards against initialization during drop by panicking in `Destroying` state.

## Dependencies
It depends on `Cell`, `UnsafeCell`, `MaybeUninit`, and `ptr`. It avoids OS TLS keys and destructor guards.

## Integration Points
`sys/thread_local/mod.rs` selects this for wasm without atomics, UEFI, zkvm, Trusty, and Vexos. `thread/local.rs` uses the macro path uniformly regardless of backend.

## Risks
Because values live in statics, destructor semantics differ from real per-thread TLS. Recursive initialization behavior is marked with a FIXME and may be surprising. The safety of `Sync` relies entirely on the no-thread target assumption.

## Test/Build Signals
Target builds for no-thread platforms validate cfg selection. Generic `thread_local!` tests can exercise lazy/eager behavior where the target test harness supports them.
