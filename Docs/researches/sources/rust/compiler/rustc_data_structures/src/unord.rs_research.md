# Research: sources/rust/compiler/rustc_data_structures/src/unord.rs

## Purpose

`unord.rs` defines collection wrappers that deliberately hide internal iteration order to support deterministic compiler computations, especially in the query system.

## Important APIs/Data Structures

`UnordItems<T, I>` is an order-hiding iterator facade with order-insensitive combinators and explicit sorted collection methods. `UnordSet<V>`, `UnordMap<K, V>`, and `UnordBag<V>` wrap `FxHashSet`, `FxHashMap`, and `Vec`. `ExtendUnord` permits extending only other unordered collections. Helper functions `to_sorted_vec` and `hash_iter_order_independent` provide deterministic sorting and order-independent stable hashing.

## Control Flow

Collections expose `items` or `into_items` rather than `IntoIterator`. Callers can filter, map, count, test predicates, or explicitly sort by `ToStableHashKey` or `StableCompare` before collecting ordered output. Stable hashing hashes length, then either the single element directly or combines per-item fingerprints commutatively for larger collections.

## Dependencies

The module depends on `FxHashMap`, `FxHashSet`, `FxBuildHasher`, `Fingerprint`, stable hashing traits, `StableCompare`, `ToStableHashKey`, and rustc serialization macros `Encodable_NoContext` and `Decodable_NoContext`.

## Integration Points

These types are intended for compiler data paths where exposing hash-map order could cause nondeterminism. The negative `IntoIterator` impls force callers to choose order-insensitive operations or stable sorting.

## Risks

The API reduces accidental order leaks but cannot prevent intentional leaks through interior mutability inside `Fn` closures. Stable sorting depends on correct `ToStableHashKey` or `StableCompare` implementations. Order-independent hashing must preserve collision expectations for stable incremental behavior.

## Test/Build Signals

Build success exercises negative impls, const defaults, serialization derives, and stable hashing integration. Tests should verify inability to iterate directly, deterministic sorted output, order-independent hashes for different insertion orders, map/set/bag conversion, and `ExtendUnord` restrictions.
