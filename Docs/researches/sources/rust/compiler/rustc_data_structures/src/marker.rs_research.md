# Research: sources/rust/compiler/rustc_data_structures/src/marker.rs

## Purpose
This module defines dynamic thread-safety marker traits used when rustc can run in serial or parallel modes. `DynSend` and `DynSync` represent values that are safe to send/share if `sync::is_dyn_thread_safe()` has enabled threaded execution.

## Important APIs/Data Structures
The unsafe auto traits `DynSend` and `DynSync` have negative impls matching standard non-thread-safe types and positive impls for known-safe standard and rustc data structures. Helper assertions include `assert_dyn_sync`, `assert_dyn_send`, and value-taking variants. `IntoDynSyncSend<T>` wraps already `Send`/`Sync` values to satisfy dynamic traits.

## Control Flow
Macros group negative impls, already-`Send`/`Sync` impls, and generic container impls. The implementation mirrors standard thread-safety structure but applies dynamic traits instead of `Send`/`Sync`.

## Dependencies
It uses allocator APIs, `PointeeSized`, standard collections/sync types, rustc data structures, and external crates such as `hashbrown`, `indexmap`, `thin_vec`, and `smallvec`.

## Integration Points
`sync::FromDyn`, `sync::Lock`, `sync::parallel`, `FreezeLock`, and `Sharded` rely on these traits to gate data movement under dynamic parallel mode.

## Risks
Unsafe trait impls are correctness-critical. Missing impls block otherwise safe parallel code; overly broad impls can permit unsound sharing. The list must track both standard library behavior and rustc wrapper types.

## Test/Build Signals
Compile-time trait assertions in related tests, such as `OwnedSlice` send/sync checks, are the primary local signal.
