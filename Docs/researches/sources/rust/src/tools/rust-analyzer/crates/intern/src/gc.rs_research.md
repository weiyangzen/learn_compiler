# Research: sources/rust/src/tools/rust-analyzer/crates/intern/src/gc.rs

## Purpose
This file implements mark-and-sweep garbage collection for GC-mode interned values and interned slices. It lets rust-analyzer retain comfortable copyable interned refs while periodically removing globally stored values that are no longer reachable.

## Important APIs and Data Structures
`GarbageCollector` owns an `alive` address set and a list of registered storages. `GcInternedVisit` and `GcInternedSliceVisit` are visitor traits used by interned values to mark reachable interned children. Private `Storage` trait implementations for `InternedStorage<T>` and `InternedSliceStorage<T>` bridge generic intern/slice storage into the collector.

## Control Flow
Clients create a collector, register all relevant GC-enabled storages, and call unsafe `collect`. Collection reserves space based on total storage length, marks all values with external strong references, recursively visits their children, then sweeps each storage. Sweeping walks DashMap shards and erases raw table buckets whose addresses were not marked. Rayon is used for parallel sweeping unless running under Miri.

## Dependencies
The implementation depends on `dashmap` shard access, `hashbrown::raw::RawTable`, `rayon`, `rustc_hash::FxHashSet`, and `triomphe::{Arc, ThinArc}`. It uses `InternedRef`, `InternedSliceRef`, `Internable`, and `SliceInternable` from the same crate.

## Integration Points
GC registration is tied to `Internable::USE_GC` and `SliceInternable::USE_GC` through const assertions. Visitor implementations in downstream crates must call `mark_interned_alive` and `mark_interned_slice_alive` and continue traversal only when a value was newly marked. The `prevent-gc` feature makes `collect` return early.

## Risks
`collect` is unsafe because all relevant storages must be registered, all live values must be discoverable, and visitor implementations must mark every reachable child. Raw-table erasure is unsafe and copied from DashMap internals, so dependency internals matter. Parallel sweeping requires no concurrent unrecorded references and correct address identity.

## Test/Build Signals
The local test module exercises simple interning and GC behavior for strings and slice-like values. Miri-specific paths avoid rayon. Strong signals are `cargo test -p intern` and targeted tests around recursive reachability and storage cleanup.
