# Research: sources/rust/compiler/rustc_data_structures/src/sso/set.rs

## Purpose
`SsoHashSet` provides a small-storage-optimized set by wrapping `SsoHashMap<T, ()>`.

## Important APIs/Data Structures
The main type is `SsoHashSet<T> { map: SsoHashMap<T, ()> }`. It exposes constructors, clear, capacity/len/is_empty, iter/drain, reserve, shrink, retain, take, get, insert, remove, contains, from-iterator, extend, into-iterator, and debug formatting.

## Control Flow
All operations delegate to the underlying map and adapt `(key, ())` entries back into keys through `entry_to_key`. Inserts return whether the key was newly absent.

## Dependencies
The module depends on `SsoHashMap`, standard hashing, formatting, and iterator traits.

## Integration Points
It gives compiler code the same small-map allocation avoidance for set workloads.

## Risks
The API is a subset of `HashSet` and inherits `SsoHashMap`'s storage migration and iteration-order differences. Set algebra APIs are intentionally absent.

## Test/Build Signals
No dedicated local tests are included in the listed files; correctness is tied to map behavior and downstream users.
