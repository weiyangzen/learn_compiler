# Research: sources/rust/compiler/rustc_data_structures/src/sso/map.rs

## Purpose
`SsoHashMap` is a small-storage-optimized hash map that stores up to eight entries inline in an `ArrayVec` and migrates to `FxHashMap` when it grows.

## Important APIs/Data Structures
`SsoHashMap<K, V>` has `Array(ArrayVec<(K, V), 8>)` and `Map(FxHashMap<K, V>)` variants. It implements common map APIs: constructors, capacity/length checks, iterators, keys/values, drain, reserve, shrink, retain, insert, remove, get, get_mut, `contains_key`, indexing, extend/from-iterator, and a limited `Entry` API.

## Control Flow
Small maps linearly scan the array for lookup/update. Insert pushes into the array until full, then drains into an `FxHashMap`. `reserve` and `extend_reserve` proactively migrate when requested capacity exceeds inline storage. `shrink_to_fit` can migrate a small map back to array storage.

## Dependencies
The module uses `arrayvec`, `either`, `FxHashMap`, standard hashing, formatting, and indexing traits.

## Integration Points
`SsoHashSet` is built on `SsoHashMap<T, ()>`. Compiler code with frequently tiny maps can use this to avoid hash table allocation.

## Risks
The API intentionally omits many `HashMap` features and uses `&K` rather than generic borrowed keys for performance reasons. Array iteration order and map iteration order differ after migration.

## Test/Build Signals
No dedicated tests are listed in this work item; set behavior indirectly exercises map operations where used.
