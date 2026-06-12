# Research: sources/rust/compiler/rustc_thread_pool/src/tlv.rs

## Purpose
This module provides a tiny thread-local value mechanism for preserving a raw pointer-sized context when jobs move across Rayon worker threads.

## Important APIs/Data Structures
`TLV` is a thread-local `Cell<*const ()>` initialized to null.

`Tlv` is a `Copy`, `Clone` wrapper around `*const ()`. `Tlv::null` constructs a null value.

`set` stores a `Tlv` in the current thread's `TLV`, and `get` reads it back.

`Tlv` has unsafe `Sync` and `Send` impls, allowing the raw marker to travel through job metadata.

## Control Flow
There is no complex control flow. The caller constructs or receives a `Tlv`, calls `set` before running code that should observe it, and `get` reads the current thread-local pointer. Static spawn jobs in the listed `spawn/mod.rs` use `Tlv::null()`.

## Dependencies
The file depends only on `std::cell::Cell`, `std::ptr`, and the standard `thread_local!` macro.

## Integration Points
`spawn/mod.rs` passes a `Tlv` to `HeapJob::new`; other job producers in the crate can preserve or restore this thread-local marker when moving work between workers. The module is intentionally crate-private except for the thread-local static visibility needed inside the crate.

## Risks
The pointer is untyped and lifetime-agnostic. Safety depends entirely on higher-level code ensuring the pointed-to value, if non-null, remains valid when observed. The unsafe `Send` and `Sync` impls are acceptable only because this wrapper does not dereference the pointer itself.

## Test/Build Signals
No listed file directly tests `tlv.rs`. Build coverage comes from job creation paths such as `spawn/mod.rs`, which must compile with `Tlv::null` and the `HeapJob` API.
