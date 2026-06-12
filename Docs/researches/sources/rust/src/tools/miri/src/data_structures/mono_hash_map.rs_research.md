# Research: sources/rust/src/tools/miri/src/data_structures/mono_hash_map.rs

## Purpose
This file implements `MonoHashMap`, a monotonic `FxHashMap` wrapper tailored to Miri memory allocation maps. It allows shared lookups to return stable references by storing values in boxes and restricting shared mutation to insertion.

## Important APIs and Data Structures
- `MonoHashMap<K, V>` wraps `RefCell<FxHashMap<K, Box<V>>>`.
- `iter` exposes read-only iteration through a closure to keep the internal `RefCell` borrow alive safely.
- The `AllocMap<K, V>` implementation provides contains, insert, remove, collect, shared `get_or`, shared `get`, and mutable `get_mut_or`.
- Unsafe reference returns in `get_or` and `get` rely on boxed values not moving or being removed while only `&self` is held.

## Control Flow
Mutable methods use `RefCell::get_mut`, which requires `&mut self`, to perform ordinary map insertion and removal. Shared `get_or` first checks for an existing value under an immutable borrow, returns a raw-pointer-derived reference if present, otherwise creates the value outside the mutable borrow, inserts it, and returns a stable reference into the inserted box. `get` follows the same raw-pointer pattern for existing values. `iter` calls the user closure with an iterator over borrowed boxed values.

## Dependencies
The file depends on `FxHashMap`, `RefCell`, `Entry`, borrowing and hashing traits, and Miri's `AllocMap` trait. Its design is tailored to memory code that needs shared read access with occasional insertion.

## Integration Points
The primary consumer is Miri memory management, which can ask for allocation metadata while holding shared access to the map. The closure-based iterator exists for Priroda to iterate over evaluator memory. The `AllocMap` trait integration lets this type satisfy the allocation-map interface used elsewhere.

## Risks
The unsafe references are valid only because entries cannot be removed or moved through shared access. Introducing any `&self` removal, replacement, or rehash-moving of unboxed values would invalidate the safety argument. `get_or` assumes `try_insert` succeeds after the earlier miss; concurrent or reentrant insertion of the same key through the same map would panic. The comment has a spelling issue in "priroda", but no behavioral impact.

## Test and Build Signals
There are no local unit tests. Signals come from memory-map integration tests, allocation lookup/creation paths, and any Priroda iteration use. Targeted tests would cover repeated `get_or`, insertion from a vacant closure that performs other lookups, `get` stability across later insertions, and mutable removal only through `&mut self`.
