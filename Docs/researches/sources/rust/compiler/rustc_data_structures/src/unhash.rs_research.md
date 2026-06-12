# Research: sources/rust/compiler/rustc_data_structures/src/unhash.rs

## Purpose

`unhash.rs` defines hash-map and hash-set aliases backed by a no-op hasher for keys that already provide high-quality hash-like `u64` values.

## Important APIs/Data Structures

The public aliases are `UnhashMap<K, V>`, `UnhashSet<V>`, and `UnindexMap<K, V>`. `Unhasher` stores one `u64` value and implements `Hasher`.

## Control Flow

`finish` returns the stored value. `write_u64` records the value and debug-asserts that no previous value was mixed. General `write(&[u8])` is unimplemented, forcing callers to use hash implementations that write exactly one `u64`.

## Dependencies

The module depends on `std::collections::{HashMap, HashSet}`, `std::hash::{BuildHasherDefault, Hasher}`, and `indexmap::IndexMap`.

## Integration Points

This is intended for compiler key types such as fingerprints that already behave like hashes. The aliases let those keys avoid a second hashing pass in standard and index-preserving maps.

## Risks

Using this hasher with ordinary `Hash` implementations will panic through `write` or produce poor distribution if multiple writes occur. It is not a secure or mixing hasher and should be reserved for prehashed keys.

## Test/Build Signals

Build success checks the alias and `Hasher` contract. Useful tests would cover a key that writes one `u64`, panic behavior for byte writes, and debug assertion behavior for multiple `write_u64` calls.
