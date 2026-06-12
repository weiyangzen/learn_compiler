# Research: sources/rust/compiler/rustc_type_ir/src/data_structures/delayed_map.rs

## Purpose

`delayed_map.rs` defines tiny caching helpers that postpone allocating and hashing until a caller has inserted more than a small cutoff number of entries. They are optimized for type folders where most traversals are small and caching only pays off for rare large inputs.

## Important APIs and Data Structures

- `CACHE_CUTOFF` is `32`.
- `DelayedMap<K, V>` stores a `HashMap<K, V>` and an insertion count.
- `DelayedSet<T>` stores a `HashSet<T>` and an insertion count.
- Public methods are `insert`/`get` for `DelayedMap` and `insert`/`contains` for `DelayedSet`.

## Control Flow

Before `count` reaches the cutoff, `insert` only increments the count and returns as if the entry were new; no key is cached. Once the cutoff is reached, insertion goes through cold helper functions and uses the real hash map or set. Lookups return no match until the cache is populated, then delegate to cold lookup helpers.

## Dependencies

The file depends on standard `Hash`/`Eq` traits and crate-local `HashMap`/`HashSet` aliases.

## Integration Points

These helpers are used by type folding or visiting code that wants cycle/repetition protection only after it becomes worthwhile for large pathological types.

## Risks

Before the cutoff, duplicates are intentionally not detected. This is only correct for users where early duplicate detection is a performance optimization rather than required semantics. The cutoff is a heuristic and may need tuning if traversal patterns change.

## Test and Build Signals

Signals include unit or integration behavior where small traversals avoid cache overhead and large repeated structures terminate quickly. Direct tests should verify that duplicates are ignored before the cutoff and detected after the backing cache activates.
