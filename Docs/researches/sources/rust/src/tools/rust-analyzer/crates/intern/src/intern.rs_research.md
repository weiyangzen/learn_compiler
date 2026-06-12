# Research: sources/rust/src/tools/rust-analyzer/crates/intern/src/intern.rs

## Purpose
This file implements global interning for single values. It supports non-GC mode, where owned `Interned<T>` handles remove values when the last external owner drops, and GC mode, where copyable `InternedRef<T>` handles can be used until an explicit collector removes unreachable entries.

## Important APIs and Data Structures
`Interned<T>` owns a `triomphe::Arc<T>`. `InternedRef<'a, T>` is a copyable borrowed arc wrapper. `InternStorage<T>` lazily initializes a global `DashMap<Arc<T>, ()>`. `Internable` is the trait for internable types, with `USE_GC` and `storage`. The exported `impl_internable!` macro creates per-type static storage for GC or non-GC modes.

## Control Flow
`Interned::new` and `Interned::new_gc` choose the correct shard by hash, lock it, find or insert an `Arc<T>` atomically through raw table APIs, and return an owned or borrowed handle. Non-GC `Drop` removes the map entry when only the dropping owner and map remain, then shrinks underused shards. Equality and hashing for both owned and borrowed handles use pointer identity.

## Dependencies
The module depends on `dashmap`, `hashbrown::raw::RawTable`, `rustc_hash::FxBuildHasher`, `triomphe::{Arc, ArcBorrow}`, and standard pointer/refcount APIs. It is used by the crate root and GC implementation.

## Integration Points
Downstream crates opt in by invoking `impl_internable!`. GC-mode clients usually store `InternedRef` transiently and convert to `Interned` for long-lived query outputs. The GC code uses `strong_count`, `as_raw`, and `from_raw`-style invariants to mark and retain values.

## Risks
The lifetime on `InternedRef` is only sound in non-GC mode when it does not outlive the owned `Interned`; in GC mode `change_lifetime` is intentionally advisory and makes collection unsafe unless callers satisfy GC preconditions. Raw pointer reconstruction through `from_raw` and `decrement_refcount` has strict provenance and refcount requirements. DashMap raw table manipulation must remain atomic per shard.

## Test/Build Signals
Unit tests in `gc.rs` and related intern tests validate equality, deduplication, drop cleanup, and GC behavior. Compile-time const assertions in callers catch misuse of `new` versus `new_gc` for the wrong mode.
