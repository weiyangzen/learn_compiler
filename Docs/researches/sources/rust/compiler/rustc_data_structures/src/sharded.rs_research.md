# Research: sources/rust/compiler/rustc_data_structures/src/sharded.rs

## Purpose
This module provides sharded lock-backed storage to reduce contention in parallel compiler mode while collapsing to a single lock in serial mode.

## Important APIs/Data Structures
`Sharded<T>` is either `Single(Lock<T>)` or `Shards(Box<[CacheAligned<Lock<T>>; 32]>)`. `ShardedHashMap<K, V>` aliases a sharded `hashbrown::HashTable`. APIs include shard selection/locking by value, hash, or index; `lock_shards`; `try_lock_shards`; map `get`, `get_or_insert_with`, `insert_unique`; and interning helpers.

## Control Flow
`Sharded::new` checks `is_dyn_thread_safe()` to choose single or sharded storage. Shard index selection uses high hash bits after ignoring hashbrown control bits. Map methods precompute `FxHasher` hashes, lock the matching shard, and use hashbrown raw table entries.

## Dependencies
The module uses `either`, `hashbrown::hash_table`, `FxHasher`, and sync primitives (`CacheAligned`, `Lock`, `Mode`, `is_dyn_thread_safe`).

## Integration Points
The type supports concurrent compiler caches and interning tables. `IntoPointer` enables pointer-identity containment checks for interned references.

## Risks
Mixing `get_shard_by_value` with `get_shard_by_hash` requires hashes computed consistently with `FxHasher`. `insert_unique` only panics on duplicates in debug builds; release builds can contain duplicate keys with arbitrary lookup results.

## Test/Build Signals
No local tests are present; correctness depends on integration tests of caches using sharded maps under serial and parallel modes.
