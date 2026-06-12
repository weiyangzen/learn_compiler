# Research: sources/rust/compiler/rustc_metadata/src/rmeta/decoder.rs

## Purpose

This file is the main reader for Rust crate metadata in the `rmeta` format. It validates and owns the raw metadata blob, decodes the crate header/root, turns lazy offsets into typed values, remaps encoded crate numbers into the current compilation session, reconstructs spans/source files/hygiene data, and exposes decoded crate contents through `CrateMetadata` helper methods used by extern query providers.

It deliberately separates early blob decoding from full metadata decoding. `BlobDecodeContext` can decode format-level structures before a `TyCtxt` and `CrateMetadata` are available, while `MetadataDecodeContext` adds access to the current `TyCtxt`, crate-number mapping, span decoding, hygiene decoding, and allocation decoding.

## Important APIs and data structures

`MetadataBlob` wraps an `OwnedSlice` of bytes and runs `MemDecoder` validation at construction. It provides `check_compatibility`, `get_header`, `get_root`, and `list_crate_metadata`, so it is the first boundary between raw object/archive data and typed metadata.

`CrateMetadata` is the in-memory representation of one loaded upstream crate. It stores the raw `MetadataBlob`, decoded `CrateRoot`, predecoded trait and incoherent impl indexes, optional raw proc macro handles, source-map import cache, def-path-hash map, expansion-hash cache, allocation decoding state, def-key cache, crate-number mapping, dependency kind/source, privacy/usage flags, hygiene context, and diagnostic extern-crate provenance.

`CrateNumMap` maps crate numbers as encoded in an upstream crate to crate numbers in the current session. This file consistently uses `map_encoded_cnum_to_current` and `reverse_translate_def_id` where metadata crosses that boundary.

`LazyDecoder`, `MetaBlob`, and `MetaDecoder` are the core traits for decoding `LazyValue`, `LazyArray`, and `LazyTable`. They track `LazyState` so that relative lazy offsets are interpreted in the same order in which the encoder wrote them.

`DecodeIterator` is an exact-size, trusted-length iterator over a decoded `LazyArray`. It allows lazy arrays to be consumed without first materializing a `Vec`.

`MetadataDecodeContext` implements `TyDecoder` and `SpanDecoder`. It supplies the type interner, type shorthand cache keying, `AllocId` decoding session, crate-number remapping, syntax context decoding, expansion ID decoding, and span/source-file reconstruction.

## Control flow

Loading starts with `MetadataBlob::new`, then compatibility checks use `METADATA_HEADER` and the version string stored at a fixed position. `root_pos` reads the root pointer after the header, and `get_header`/`get_root` decode lazy values at that absolute position.

Lazy decoding enters through `LazyValue::decode` or `LazyArray::decode`. A decoder is created at the lazy value position, the lazy state is set to `NodeStart`, and nested lazy references are read as backward or forward distances relative to the containing node.

`CrateMetadata::new` builds the usable crate object from a blob/root pair. It predecodes trait impl buckets, the interpreter allocation index, and the def-path-hash map. It then builds incoherent impl indexes with a full metadata decode context because their keys can contain typed metadata.

Most `CrateMetadata` methods are focused table readers. They fetch a table slot from `root.tables`, decode the lazy payload with `(self, tcx)`, and translate local `DefIndex` values into current-session `DefId`s. Examples include `get_adt_def`, `get_visibility`, `get_module_children`, `get_associated_item`, `get_implementations_of_trait`, and exported-symbol accessors.

Span decoding reads a compact `SpanTag`, handles indirect span shorthands, reconstructs local or foreign `SourceFile` metadata with `imported_source_file`, translates byte positions into the local source map, and avoids parent-span reconstruction for foreign spans. Proc-macro crates have special guardrails because their dependencies are not loaded for metadata decoding.

Source-map import is cached by encoded source-file index. It imports only enough source-file data for spans and debuginfo, adjusts remapped rust-src/rustc-dev paths when configured, and registers imported files in the current session source map.

## Dependencies

The file depends heavily on `rustc_middle` for `TyCtxt`, `TyDecoder`, MIR allocation decoding, type construction, visibility, ADT and associated item construction, lib/diagnostic item containers, and query-facing data types.

It uses `rustc_span` for spans, source files, hygiene, symbols, source path remapping, and expansion hashes. Span/hygiene correctness depends on matching the encoder's `SpanTag`, source-map table, syntax-context table, expansion-data table, and expansion-hash table.

It depends on `rustc_serialize::opaque::MemDecoder` and the derived `Decodable`/`LazyDecodable` implementations for the binary wire format. It also relies on `crate::rmeta::table::IsDefault` for defaulted lazy table entries.

`CStore` integration appears inside span decoding for foreign source files and in public provider glue re-exported from `decoder/cstore_impl.rs`.

## Integration points

`pub(super) use cstore_impl::provide` makes the decoder's provider setup available to `rmeta::provide`.

`MetadataBlob::check_compatibility`, `get_header`, and `get_root` are used by crate loading to decide whether metadata is compatible and whether the crate is a stub, proc macro, or full metadata crate.

`CrateMetadata` is consumed by `CStore` and the extern query providers in `decoder/cstore_impl.rs`. Its helper methods are the implementation backend for queries such as `def_kind`, `type_of`, `module_children`, `implementations_of_trait`, `crate_hash`, `exported_symbols`, and proc macro loading.

The def-path and expansion hash lookup hooks use `def_path_hash_to_def_index` and `expn_hash_to_expn_id` to map stable hashes back into current-session IDs, which is important for incremental compilation, diagnostics, and cross-crate references.

`list_crate_metadata` is an inspection/debugging path for listing root data, lang items, features, and item trees from a metadata blob.

## Risks

Lazy offsets are order-sensitive. If encoder and decoder field order diverge, `LazyState` offset decoding can point at the wrong node or panic.

Crate-number remapping is a correctness boundary. Decoding a `CrateNum` without mapping, or trying to map proc-macro dependencies that were intentionally not loaded, can cause ICEs or invalid cross-crate IDs.

Span/source-file decoding is subtle. Foreign spans must be rebased onto their owning crate's source map, and imported source files must preserve enough line/multibyte/path data for diagnostics and debuginfo. Path-remapping logic can affect reproducibility and local path leakage.

Several table accessors `unwrap`, `expect`, or call `missing`, so missing metadata for a `DefKind` that a query assumes is present becomes an ICE. The encoder's `should_encode_*` predicates must stay aligned with these accessors.

Caches use locks and `OnceLock`; they reduce repeated decoding but make stale or incorrectly keyed data expensive to diagnose if the underlying encoded table is wrong.

## Test/build signals

Compatibility is guarded by `METADATA_HEADER`, the metadata version, and the encoded `rustc_version` string. Format changes that prevent version lookup must bump `METADATA_VERSION` in `mod.rs`.

The file contains many `debug_assert!`, `assert!`, `expect`, and `panic!` checks for malformed spans, invalid lazy offsets, missing table entries, and impossible proc-macro dependency decoding. These are important runtime signals in compiler test suites.

The best build validation is compiling crates with dependencies that exercise generics, trait impl lookup, proc macros, inlining, const evaluation, hygiene, reexports, rustdoc data, and debuginfo/source-map import. Incremental compilation also exercises def-path and expansion hash lookups.

`-Z ls`/metadata listing paths can validate root, feature, lang-item, and item-tree decoding without going through all normal query paths.
