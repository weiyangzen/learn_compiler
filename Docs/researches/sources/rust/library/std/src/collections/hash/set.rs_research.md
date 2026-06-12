# Research: sources/rust/library/std/src/collections/hash/set.rs

## Purpose

This file implements `std::collections::HashSet`. It exposes a stable set API as a wrapper around `hashbrown::hash_set`, with constructors, capacity management, membership operations, set algebra, iterator types, trait implementations, and unstable entry APIs.

## Important APIs/Data Structures

- `HashSet<T, S = RandomState, A = Global>` stores a single `base::HashSet<T, S, A>`.
- Constructors include `new`, `with_capacity`, `with_hasher`, allocator-aware variants, and const-capable `with_hasher`.
- Core methods include `capacity`, `iter`, `len`, `is_empty`, `drain`, `extract_if`, `retain`, `clear`, `hasher`, `reserve`, `try_reserve`, `shrink_to_fit`, `shrink_to`, `contains`, `get`, `insert`, `replace`, `remove`, and `take`.
- Set algebra methods include `difference`, `symmetric_difference`, `intersection`, `union`, `is_disjoint`, `is_subset`, and `is_superset`.
- Iterator structs include `Iter`, `IntoIter`, `Drain`, `ExtractIf`, `Intersection`, `Difference`, `SymmetricDifference`, and `Union`.
- Unstable entry structs include `Entry`, `OccupiedEntry`, and `VacantEntry`.

## Control Flow

Most methods delegate directly to the wrapped `hashbrown` set. Local control flow is concentrated in set algebra and entry adaptation. `intersection`, `union`, and `is_disjoint` choose the smaller or larger input first to reduce membership probes. `Difference::next` loops until an item from the first set is absent from the second; `Intersection::next` loops until an item is present in both. `symmetric_difference` chains two differences. `map_entry` converts a `hashbrown` entry enum into the public `Entry` enum. Entry methods branch between occupied and vacant states to insert, return existing entries, remove values, or expose the candidate value.

## Dependencies

The implementation depends on `hashbrown::hash_set` for storage and most algorithms. It uses `super::map::map_try_reserve_error` for converting allocation errors, `crate::alloc::{Allocator, Global}`, `Borrow`, `TryReserveError`, `fmt`, `BuildHasher`, `Hash`, `RandomState`, `Chain`, `FusedIterator`, and operator traits for `|`, `&`, `^`, and `-`.

## Integration Points

`collections/mod.rs` re-exports this module through `std::collections::hash_set` and `std::collections::HashSet`. The file has `#[cfg(test)] mod tests;`, which pulls in `set/tests.rs`. It also integrates with the crate hash infrastructure through `RandomState`, with the allocator API through the third generic parameter, and with `HashMap` support through the shared reserve-error conversion.

## Risks

- The `Eq`/`Hash` invariant is a documented logic requirement; violating it can cause incorrect results, panics, leaks, or nontermination while remaining encapsulated to the set.
- Iteration and retention are documented as O(capacity), not O(len), because empty buckets may be visited.
- Manual hashers can remove HashDoS resistance, especially for const/static construction.
- Set algebra returns references from one of the input sets, which matters for types whose equality ignores some fields.
- Unstable entry APIs expose delicate occupied/vacant state transitions and must not allow key mutation that changes hash/equality.
- `extract_if` must preserve elements when predicates return false or panic, and panic/drop behavior is an important cleanup risk.

## Test/Build Signals

The file is covered by `set/tests.rs` via `#[cfg(test)]`. It carries many stability attributes, `rustc_diagnostic_item` markers, allocator-api feature gates, const-default/const-hasher gates, and `hash_extract_if`/`hash_set_entry` feature gates. Trait impls for `Clone`, `PartialEq`, `Eq`, `Debug`, `FromIterator`, `From<[T; N]>`, `Extend`, `Default`, set operators, `IntoIterator`, exact-size iterators, and fused iterators are all compile-time compatibility signals.
