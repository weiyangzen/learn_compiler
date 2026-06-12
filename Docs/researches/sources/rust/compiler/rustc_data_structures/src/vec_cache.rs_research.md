# Research: sources/rust/compiler/rustc_data_structures/src/vec_cache.rs

## Purpose

`vec_cache.rs` implements a concurrent write-once cache from dense keys to `(value, index)` pairs. It is designed for query caching where keys and dependency indices are roughly `u32`-sized and values are `Copy`.

## Important APIs/Data Structures

`VecCache<K, V, I>` owns lazily allocated bucket arrays of `Slot<V>` plus a separate `present` index of populated keys and an atomic `len`. `Slot<V>` stores a value and an `AtomicU32` state/index. `SlotIndex` maps a flat `u32` key to `BucketIndex` plus offset. `BucketIndex` represents the 21 bucket ranges. Public cache APIs are `lookup`, `complete`, `for_each`, and `len`.

## Control Flow

`lookup` converts the key to `u32`, maps it to a slot, loads the bucket pointer, checks the slot state, and returns a copied value plus `I` if initialized. `complete` writes the real slot with compare-exchange from empty to initializing to initialized; on success it increments `len` and uniquely records the key in the `present` side table. Buckets are zero-allocated lazily under a global cold-path mutex and freed in `Drop`.

## Dependencies

The file depends on `rustc_index::Idx`, atomics, raw allocation APIs, pointer arithmetic, `Debug`, `PhantomData`, and array indexing helpers.

## Integration Points

The cache is used for compiler query caching and dependency tracking. `for_each` provides iteration over present entries without scanning the full possible key space, which matters because the bucket scheme covers all `u32` keys.

## Risks

This module contains substantial unsafe code: raw allocation, zero initialization, atomic publication, pointer arithmetic, and manual deallocation. It assumes `V: Copy`, no racing `complete` calls for the same key, and `u32`-representable key/index values. `put` panics if concurrent initialization races on the same slot.

## Test/Build Signals

The paired tests cover bucket math, total capacity, sparse allocation, concurrent inserts into distinct keys, and exhaustive checks outside Miri. Additional signals include query-cache integration tests and sanitizer/Miri coverage where feasible for unsafe access patterns.
