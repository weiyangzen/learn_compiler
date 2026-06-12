# Research: sources/rust/library/std/src/sys/thread_local/native/mod.rs

## Purpose
This file implements macro expansion support for platforms with native compiler/runtime TLS. It chooses optimized storage shapes based on whether initialization is const or lazy and whether the value needs `Drop`.

## Important APIs/Data Structures
It re-exports `EagerStorage` and `LazyStorage`, defines `thread_local_inner!`, and defines `local_pointer!` plus `LocalPointer`. `LocalPointer` wraps a `#[thread_local] Cell<*mut ()>` for raw per-thread pointer storage.

## Control Flow
For const initializers, the macro emits either a `#[thread_local] EagerStorage<T>` when `T` needs drop or a direct `#[thread_local] T` when it does not. For lazy initializers, it emits a `#[thread_local] LazyStorage<T, ()>` for drop types or `LazyStorage<T, !>` for non-drop types. The generated thunk is passed to `LocalKey::new`.

## Dependencies
It depends on sibling `eager` and `lazy`, `Cell`, `ptr`, `#[thread_local]`, `cfg_target_thread_local`, and the unstable internal macro feature.

## Integration Points
`sys/thread_local/mod.rs` selects this module under `target_thread_local`. `thread/local.rs` invokes `thread_local_inner!` through `thread::local_impl`. `thread/current.rs` uses `local_pointer!` to store current-thread handles and ids.

## Risks
Macro hygiene is critical because user declarations can shadow names; this is why generated code uses fully qualified `$crate` paths. The const `needs_drop` branch must match storage semantics. Alignment attributes must be preserved by macro expansion.

## Test/Build Signals
Signals include thread-local macro tests, shadowing tests mentioned in comments, native TLS target builds, and thread/current tests that use local pointers.
