# Research: sources/rust/compiler/rustc_metadata/src/rmeta/mod.rs

## Purpose

This file defines the shared `rmeta` wire-format schema used by the encoder and decoder. It declares metadata headers/versioning, lazy reference types, crate root/header structs, crate dependency and impl index structs, the generated lazy table schema, span and symbol tag constants, module organization, reexports, and provider registration.

It is the contract file for the metadata format: `encoder.rs` writes these structures and `decoder.rs` reads them.

## Important APIs and data structures

`rustc_version` formats the version string stored in metadata. `METADATA_VERSION` and `METADATA_HEADER` identify the metadata format before full decoding.

`LazyValue<T>`, `LazyArray<T>`, and `LazyTable<I, T>` are compact position handles into the metadata blob. `LazyValue` stores an absolute nonzero position, `LazyArray` stores position plus element count, and `LazyTable` stores position, per-entry encoded width, and length.

`LazyState` tracks whether encoding/decoding is outside a node, at the start of a node, or after a previous lazy field. It enables relative-distance encoding for lazy positions.

`CrateHeader` contains the minimal data needed to decide whether a crate metadata blob is relevant: target triple, SVH hash, crate name, proc-macro flag, and stub flag. Changes to this struct require bumping `METADATA_VERSION`.

`CrateRoot` is the top-level metadata node. It stores crate identity/properties, dependency arrays, language/diagnostic/stability data, native/foreign module data, trait/impl indexes, interpreter allocation index, optional proc-macro data, all lazy tables, debugger visualizers, exportable/exported symbols, hygiene tables, def-path-hash map, source map, target modifiers, mitigation settings, runtime flags, symbol mangling version, and specialization flag.

`RawDefId` is the on-disk form of a `DefId`. Its `decode` method remaps the encoded crate number through `CrateMetadata`, enforcing the boundary between serialized crate numbers and current-session crate numbers.

`define_tables!` generates both `LazyTables` and `TableBuilders`. Defaulted tables store values with a defined default; optional tables store `Option<T>` entries. The table list is the central cross-crate query data schema.

`TraitImpls`, `IncoherentImpls`, `ProcMacroData`, `CrateDep`, `VariantData`, and `AttrFlags` are compact metadata payloads referenced from the root or tables.

`SpanTag`, `SpanKind`, and `SYMBOL_*` constants define compact encodings for very common span and symbol values.

## Control flow

At compile time, `provide` calls `encoder::provide` for local query providers and `decoder::provide` for extern/crate-store providers.

During encoding, `encoder.rs` fills `TableBuilders`, encodes them into `LazyTables`, builds a `CrateRoot`, and writes a pointer to that root after `METADATA_HEADER`.

During decoding, `decoder.rs` checks the header/version string, decodes the `CrateRoot`, and then uses `LazyTables` and lazy arrays/values to answer downstream queries without eagerly decoding the whole crate.

Lazy position handling is shared: the first lazy field in a node is encoded as a backward distance from the containing node start, and subsequent lazy fields are encoded as forward distances from the previous lazy field. `LazyState` enforces this sequencing.

## Dependencies

This file imports the broad set of rustc data types that can appear in crate metadata: HIR attributes/def kinds/lang items, `DefId` and def-path data, middle-layer type/MIR/codegen/stability/exported-symbol types, session config and cstore types, spans/hygiene, target options, ABI representation data, and metadata table builders.

It depends on derive macros such as `MetadataEncodable`, `LazyDecodable`, `BlobDecodable`, `TyEncodable`, and `TyDecodable` to generate the actual codec implementations used by encoder and decoder.

It includes sibling modules `decoder`, `def_path_hash_map`, `encoder`, `parameterized`, and `table`.

## Integration points

`pub(crate) use decoder::{CrateMetadata, CrateNumMap, MetadataBlob, TargetModifiers}` exposes decoder-owned types to the rest of `rustc_metadata`.

`pub use encoder::{EncodedMetadata, encode_metadata, rendered_const}` exposes metadata output and const rendering.

`pub(crate) use parameterized::ParameterizedOverTcx` is used by lazy codec code to map `'static` encoded type shapes into session lifetime shapes.

The `LazyTables` field names are consumed directly in both `encoder.rs` and `decoder/cstore_impl.rs`, so adding, removing, or renaming a table is a cross-file schema change.

`CrateRoot` and `CrateHeader` are the main compatibility boundary with object files, rlibs, dylibs, and `.rmeta` files.

## Risks

Schema changes require careful versioning. The comment on `METADATA_VERSION` and `CrateHeader` is explicit: if a change can prevent finding or comparing the rustc version, bump the format version.

Lazy references assume nonzero positions and ordered field references. A zero-byte node, out-of-order lazy reference, or mismatched field order between encode/decode is invalid.

The table schema is large and used implicitly by query names in `cstore_impl.rs`. New tables need matching encoder writes, decoder access, parameterization support if they contain `'tcx` data, and query/provider handling if externally visible.

`RawDefId` must be used for on-disk IDs that need crate-number remapping. Encoding raw `DefId` values in the wrong context risks leaking session-local crate numbers into metadata.

Span and symbol tags are compact byte-level formats; changing bit layout or constants must be coordinated with both encoder and decoder.

## Test/build signals

Metadata compatibility checks validate `METADATA_HEADER`, `METADATA_VERSION`, and `rustc_version`.

Building any crate with dependencies exercises the root and table schema. More complete coverage comes from crates with proc macros, generics, MIR/const evaluation, ADTs, traits/impls, reexports, docs, exported symbols, source maps, and hygiene.

Compiler bootstrap or rustc test suites catch many mismatches because table fields are read by extern query providers and missing required entries become ICEs.

`-Z meta-stats` and metadata listing paths provide useful observability into whether root sections and tables are present and sized as expected.
