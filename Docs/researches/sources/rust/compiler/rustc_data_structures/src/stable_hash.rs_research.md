# Research: sources/rust/compiler/rustc_data_structures/src/stable_hash.rs

## Purpose
This module defines stable hashing traits and implementations used for cross-session compiler fingerprints, incremental compilation, and deterministic identifiers.

## Important APIs/Data Structures
Core traits are `StableHashCtxt`, `StableHash`, `ToStableHashKey`, `StableOrd`, and `StableCompare`. Shim types include `RawSpan`, `RawDefId`, `RawDefPathHash`, and `StableHashControls`. The module re-exports `StableHasher` and hash output types, implements stable hashing/ordering for primitives, tuples, slices, vectors, strings, options, results, index collections, bitsets, BTree collections, and explicitly forbids standard `HashMap`/`HashSet`.

## Control Flow
Stable hash implementations feed discriminants, lengths, and ordered contents into `StableHasher`. Primitive macros delegate to ordinary `Hash` only for types whose bytes and ordering are stable across sessions. Specialized implementations handle floats via bit patterns and `Hash128` via all 128 bits.

## Dependencies
The module depends on `rustc_stable_hash`, `rustc_hashes`, `rustc_index`, `smallvec`, standard hashing/build-hasher traits, and marker types.

## Integration Points
Many data structures in this subset implement or depend on `StableHash`, including `Interned`, `SortedMap`, `Steal`, `Svh`, and `Pu128`. Higher compiler crates provide context-specific span and definition hashing.

## Risks
The trait contract is stricter than normal hashing: equality and practical inequality expectations must be reflected in the hash. Implementing stable traits for session-dependent orderings or unordered maps can break incremental correctness.

## Test/Build Signals
Tests cover domain-size hashing for bitsets/matrices and platform-stability-sensitive permutation cases for integer fields.
