# Research: sources/rust/compiler/rustc_hir/src/def_path_hash_map.rs

## Purpose

This small file configures an ordered/dense hash table used to map local `DefPathHash` local hashes to `DefIndex` values. It exists as a serialization-friendly map specialized for definition identity lookup within a single crate.

## Important APIs/Data Structures

`Config` implements `odht::Config`. Its key is `Hash64`, its value is `DefIndex`, encoded keys are eight little-endian bytes, encoded values are four little-endian bytes, and the hash function is `odht::UnHashFn`. `DefPathHashMap` is a type alias for `odht::HashTableOwned<Config>`.

## Control Flow

The implementation is direct encode/decode glue. `encode_key` writes the `Hash64` as `u64::to_le_bytes`; `decode_key` reconstructs `Hash64`. `encode_value` writes `DefIndex::as_u32`; `decode_value` reconstructs with `DefIndex::from_u32`.

## Dependencies

It depends on `rustc_hashes::Hash64`, `rustc_span::def_id::DefIndex`, and the external `odht` table traits/types. The map is consumed by `definitions.rs`.

## Integration Points

`DefPathTable` stores `def_path_hash_to_index: DefPathHashMap`. `Definitions::local_def_path_hash_to_def_id` uses the map to recover a local definition from a `DefPathHash` local component, and `DefPathTable::allocate` inserts into the map while checking for collisions.

## Risks

The map is single-crate by design, so using only the local hash is correct only when the stable crate ID is checked elsewhere. `definitions.rs` does that with debug assertions and by pairing local hashes with the table's stable crate ID. Encoding width assumes `DefIndex` fits in `u32`, consistent with its API. Endianness is fixed to little-endian for deterministic encoding.

## Test/Build Signals

Builds validate trait conformance. Definition-table tests, metadata serialization tests, and incremental compilation tests that recover definitions by hash are the relevant behavioral signals. Collision handling is tested indirectly through `DefPathTable::allocate`.
