# Research: sources/rust/compiler/rustc_metadata/src/rmeta/def_path_hash_map.rs

## Purpose

This file defines the metadata representation for the map from `DefPathHash` to `DefIndex`. The map is serialized from the current `TyCtxt` when encoding metadata and reconstructed as an owned on-disk hash table when decoding metadata from an upstream crate.

It exists to support fast stable-hash lookup without decoding the entire def-path table.

## Important APIs and data structures

`DefPathHashMapRef<'tcx>` has two variants:

`BorrowedFromTcx(&'tcx DefPathHashMap)` is the encoding-only form. It borrows the compiler's in-memory map and serializes its raw bytes.

`OwnedFromMetadata(odht::HashTable<HashMapConfig, OwnedSlice>)` is the decoding-only form. It owns a slice of bytes from the metadata blob and exposes hash-table lookup over that data.

`def_path_hash_to_def_index` looks up the local hash portion of a `DefPathHash` and returns the corresponding `DefIndex`. Calling it on the borrowed encoding variant is a logic error and panics.

The `Encodable<EncodeContext>` impl writes the raw byte length followed by the raw map bytes.

The `Decodable<BlobDecodeContext>` impl reads the byte length, clones an `OwnedSlice` view into the metadata blob, advances the decoder, and constructs an `odht::HashTable` from the raw bytes.

## Control flow

During encoding, `encoder.rs` calls `EncodeContext::encode_def_path_hash_map`, which wraps `tcx.def_path_hash_to_def_index_map()` in `BorrowedFromTcx` and serializes the raw bytes as a lazy value in `CrateRoot`.

During decoding, `CrateMetadata::new` decodes `root.def_path_hash_map` from the raw blob. This creates `OwnedFromMetadata`, verifying the raw hash-table bytes via `odht::HashTable::from_raw_bytes`.

Later, `CrateMetadata::def_path_hash_to_def_index` delegates to this type, and `provide_cstore_hooks` uses that to implement external def-path-hash-to-`DefId` lookup.

## Dependencies

The raw table type comes from `rustc_hir::def_path_hash_map::{DefPathHashMap, Config as HashMapConfig}` and `odht::HashTable`.

The encoded bytes are held with `rustc_data_structures::owned_slice::OwnedSlice`, allowing decoded metadata to refer to a stable slice of the blob without copying all entries into a Rust map.

The encoder side depends on `crate::rmeta::EncodeContext`; the decoder side depends on `crate::rmeta::decoder::BlobDecodeContext`.

## Integration points

`CrateRoot` in `mod.rs` stores `def_path_hash_map: LazyValue<DefPathHashMapRef<'static>>`.

`encoder.rs` writes the borrowed map after hygiene data and before source-map encoding.

`decoder.rs` predecodes the map in `CrateMetadata::new` and uses it for stable hash lookup. `decoder/cstore_impl.rs` exposes that lookup through `providers.hooks.def_path_hash_to_def_id_extern`.

## Risks

The enum variants are intentionally phase-specific. Calling lookup on `BorrowedFromTcx` or trying to encode `OwnedFromMetadata` panics.

The decoder slices `pos..pos + len` from the blob. Corrupt length data would panic or fail hash-table construction; the surrounding metadata validation and `from_raw_bytes` check are the main guards.

Only the local-hash portion of `DefPathHash` is used for lookup because all hashes in a crate share the same stable crate ID. Callers must already have selected the correct crate.

The raw-byte format depends on the `DefPathHashMap`/`odht` representation. Any representation change must preserve metadata compatibility expectations or be paired with a metadata format/version update.

## Test/build signals

Incremental compilation and cross-crate stable hash resolution are the strongest signals. Lookups from `def_path_hash_to_def_id_extern` should resolve upstream definitions after metadata is loaded.

Metadata decoding should fail loudly if the raw map bytes are malformed, through `from_raw_bytes(...).unwrap_or_else`.

Crates with many definitions exercise table size and lookup coverage, while proc-macro crates exercise the reduced def-path table produced by the encoder.
