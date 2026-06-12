# Research: sources/rust/library/std/src/collections/hash/map.rs

## Purpose
This file implements the public `std::collections::HashMap` API as a wrapper around `hashbrown`'s SwissTable implementation, adding std stability attributes, documentation, allocator support, entry APIs, iterators, and trait impls.

## Important APIs/Data Structures
The central type is `HashMap<K, V, S = RandomState, A: Allocator = Global> { base: hashbrown::hash_map::HashMap<...> }`. Public iterator/view types include `Iter`, `IterMut`, `IntoIter`, `Keys`, `Values`, `ValuesMut`, `IntoKeys`, `IntoValues`, `Drain`, and `ExtractIf`. Entry APIs are `Entry`, `OccupiedEntry`, `VacantEntry`, and unstable `OccupiedError`.

## Control Flow
Constructors create hashbrown maps with default or supplied hashers/allocators. Most methods delegate directly to `self.base` for capacity, iteration, lookup, insertion, removal, retention, reserve/shrink, and disjoint mutable lookup. `entry` maps hashbrown's rustc-specific entry enum into std's `Entry`. Iterator impls wrap base iterators and project keys, values, or pairs. `try_reserve` maps hashbrown errors into std `TryReserveError`.

## Dependencies
The file depends on `hashbrown::hash_map`, `RandomState`, `BuildHasher`, `Hash`, `Borrow`, `Allocator`/`Global`, formatting traits, indexing, `FusedIterator`, and collection reserve error types.

## Integration Points
This is the user-facing map implementation exported by `std::collections`. It integrates with `HashSet` patterns, random seeding through `RandomState`, allocator API experiments, diagnostic items used by rustc, and standard iterator/collection traits such as `FromIterator`, `Extend`, `IntoIterator`, `Clone`, `Debug`, `Eq`, and `Index`.

## Risks
Because behavior mostly delegates to hashbrown, std/hashbrown API and semantic drift is the main risk. Hash/equality logic errors are contained but can produce panics, leaks, or nontermination. `get_disjoint_unchecked_mut` is unsafe if keys overlap. Iteration order is arbitrary and O(capacity) in several paths, which is documented but easy for users to miss.

## Test/Build Signals
`#[cfg(test)] mod tests` indicates local tests in a sibling test module. Doctests in extensive examples cover public behavior. Benchmarks under `std/benches/hash` provide performance signals. Compilation also checks many stability attributes and rustc diagnostic item names.
