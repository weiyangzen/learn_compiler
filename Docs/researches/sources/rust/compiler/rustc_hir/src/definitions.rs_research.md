# Research: sources/rust/compiler/rustc_hir/src/definitions.rs

## Purpose

This file owns the local definition table for a crate. It maps `DefIndex` values to stable path keys, computes `DefPathHash` values, assigns per-parent disambiguators, builds printable `DefPath`s, and supports reverse lookup from path hashes to local definitions.

## Important APIs/Data Structures

`DefPathTable` stores the crate's `StableCrateId`, `index_to_key`, local def-path hashes, and `DefPathHashMap`. `Definitions` wraps the table. `DefKey` combines an optional parent `DefIndex` with `DisambiguatedDefPathData`. `DefPathData` enumerates path components such as type/value/macro/lifetime namespaces, impls, closures, constructors, anonymous constants, opaque types, RPITIT associated types, and synthetic coroutine bodies. `PerParentDisambiguatorState` tracks next disambiguator values per `(parent, DefPathData)` pair.

## Control Flow

`Definitions::new` creates the crate-root key at `CRATE_DEF_INDEX` and seeds the root hash from the stable crate ID. `Definitions::create_def` chooses the next per-parent disambiguator, computes a child hash from the parent hash and key data, and allocates the new entry. `DefPathTable::allocate` appends the key/hash and inserts the local hash into the reverse map, panicking on collisions. `DefPath::make` walks parent links upward until `CrateRoot`, then reverses the collected path.

## Dependencies

It depends on stable hashing infrastructure, `IndexVec`, `FxHashMap`, span def-id types, symbols/keywords, tracing, and `def_path_hash_map::DefPathHashMap`. It re-exports `DefPathHash` from `crate::def_id`.

## Integration Points

`def.rs` maps `DefKind` values into `DefPathData`, so these files must evolve together. Incremental compilation, metadata, diagnostics, and debug output depend on stable def-path hashes and printable paths. Reverse lookup is used when resolving a local `DefPathHash` back to a `LocalDefId`.

## Risks

Stable hashing is correctness-critical. Changing `DefPathData`, hash inputs, or disambiguator behavior can invalidate incremental caches or change external identity. Hash collisions abort compilation. Multiple `PerParentDisambiguatorState` instances are not globally unique; callers must use the correct parent state. `DefPathData` variants should only be added in sync with `DefKind`.

## Test/Build Signals

Incremental compilation tests, metadata tests, stable-hash tests, and any tests asserting def-path strings are important. A full compiler build catches serialization and enum synchronization errors. Debug assertions help catch parent/disambiguator mismatches in debug builds.
