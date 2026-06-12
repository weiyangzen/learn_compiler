# Research: sources/rust/compiler/rustc_data_structures/src/sync.rs

## Purpose
This module is the synchronization facade for rustc data structures, exposing APIs that adapt to serial or parallel compiler execution.

## Important APIs/Data Structures
It re-exports lock guards, `AtomicU64`, `FreezeLock`, `Lock`, dynamic thread-safety mode helpers, parallel functions, append-only vectors, worker-local types, and marker traits. It defines `CacheAligned`, `HashMapExt::insert_same`, and an `RwLock<T>` wrapper around `parking_lot::RwLock`.

## Control Flow
The nested `mode` module stores global dynamic thread-safe mode in an `AtomicU8`, initialized by `set_dyn_thread_safe_mode`. `check_dyn_thread_safe` returns a `FromDyn<()>` proof object when parallel mode is active. `RwLock` methods delegate to parking_lot and optionally use try-lock panic behavior when `ERROR_CHECKING` is enabled.

## Dependencies
The module depends on `parking_lot`, standard collections/hashing, and sibling modules `freeze`, `lock`, `parallel`, `vec`, and `worker_local`.

## Integration Points
Nearly every concurrent data structure in this subset uses sync exports: `Steal`, `Sharded`, `jobserver`, `FreezeLock`, and parallel traversal helpers. Dynamic marker traits from `marker.rs` are re-exported here.

## Risks
Accessing dynamic mode before initialization panics. The dynamic mode can only be initialized once or to the same value. The `RwLock` wrapper is always parking_lot-based here, so users should rely on the facade rather than assuming standard-library semantics.

## Test/Build Signals
No direct tests are listed; compile-time integration with sibling sync modules and downstream parallel tests provide coverage.
