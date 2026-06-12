# Research: sources/rust/compiler/rustc_hir/src/tests.rs

## Purpose
Contains a unit test ensuring `DefPathHash` depends on the defining crate's stable crate ID in both its crate-id and local-hash halves.

## Important APIs/Data Structures
- Test `def_path_hash_depends_on_crate_id`.
- Helper `mk_test_hash(stable_crate_id)` builds a root `DefKey` and computes its stable hash from a parent hash.
- Uses `StableCrateId`, `DefPathHash`, `Hash64`, `DefKey`, `DefPathData`, and `DisambiguatedDefPathData`.

## Control Flow
The test initializes session globals for Edition 2024, creates two `StableCrateId`s for the same crate name with different disambiguator/version inputs, computes hashes, and asserts both `stable_crate_id()` and `local_hash()` differ.

## Dependencies
Depends on `rustc_span` session globals and edition handling, definition-path data from `crate::definitions`, and hash types from `rustc_hashes` and `rustc_span::def_id`.

## Integration Points
This test guards definition path hashing behavior used by metadata, incremental compilation, and collision mitigation. It specifically preserves the ability to change crate disambiguation to avoid local `DefPathHash` collisions.

## Risks
The test assumes `StableCrateId::new` inputs produce distinct stable IDs and that root key hashing incorporates parent hash data. Changes to hash construction could make local hashes independent of crate identity, weakening collision recovery.

## Test/Build Signals
Run by the `rustc_hir` crate unit test suite. Failing assertions indicate a regression in stable definition path hashing.
