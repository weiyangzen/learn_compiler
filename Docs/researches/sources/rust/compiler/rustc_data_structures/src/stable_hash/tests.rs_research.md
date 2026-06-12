# Research: sources/rust/compiler/rustc_data_structures/src/stable_hash/tests.rs

## Purpose
These tests guard stable hashing against platform-sensitive regressions and missing structural information.

## Important APIs/Data Structures
The file implements a panic-only `StableHashCtxt` for `()`, a helper `hash<T: StableHash>`, and tests over `DenseBitSet`, `BitMatrix`, primitive integer field permutations, and `isize` tuple hashing.

## Control Flow
Each test computes `Hash128` values using `StableHasher::new()` and compares hashes for unequal data. Permutation tests swap adjacent field values and require the hash to change.

## Dependencies
The tests depend on `rustc_index::bit_set`, stable hash traits, and `Hash128`.

## Integration Points
They protect assumptions used by incremental compilation across hosts with different endianness or pointer sizes.

## Risks
The tests do not assert fixed expected hash values in this version; they mostly catch collisions for selected patterns and missing dimension data.

## Test/Build Signals
Failures indicate a stable hashing implementation omitted relevant data or compressed values in a way that loses ordering/permutation information.
