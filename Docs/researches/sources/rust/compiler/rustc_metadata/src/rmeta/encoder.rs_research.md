# Research: sources/rust/compiler/rustc_metadata/src/rmeta/encoder.rs

## Purpose

This file writes Rust crate metadata in the `rmeta` format. It traverses `TyCtxt` data for the local crate, selectively serializes only cross-crate-relevant information into lazy arrays and lazy tables, writes a `CrateRoot` that points to those sections, and stores the root position in the metadata header.

It also implements compact encoding for spans, symbols, types, interpreter allocation IDs, proc-macro metadata, source maps, hygiene data, trait impl indexes, exported symbols, and MIR needed by downstream crates.

## Important APIs and data structures

`EncodeContext<'a, 'tcx>` owns the `opaque::FileEncoder`, `TyCtxt`, feature set, `TableBuilders`, lazy-state tracker, shorthand maps for spans/types/predicates/symbols, interpreter allocation set, source-file cache and required-source-file set, proc-macro flag, and hygiene encoding context.

`LazyValue`, `LazyArray`, and `LazyTable` implement `Encodable<EncodeContext>` by writing compact lazy distances. `EncodeContext::lazy` and `lazy_array` encode payloads immediately and return position handles to be embedded later.

`SpanEncoder` for `EncodeContext` writes compact `SpanTag` data, indirect span shorthands, source-file indexes, and foreign crate numbers when needed. It records required source files as spans are encoded.

The `record!`, `record_array!`, and `record_defaulted_array!` macros encode a value lazily and set the corresponding table builder slot while avoiding multiple mutable-borrow problems.

The `should_encode_*` predicate functions are the policy layer for what metadata each `DefKind` needs: spans, attrs, expansion IDs, visibility, stability, MIR, variances, generics, type, function signature, constness, const metadata, and type-const payloads.

`EncodedMetadata` is the final product wrapper. It can mmap full metadata, optionally keep a small stub metadata buffer, expose full/stub bytes, and serialize/deserialize those bytes for compiler workflows.

## Control flow

`encode_metadata` is the entry point. It asserts dep-graph tracking is ignored for the outer operation, optionally writes a stub header to `ref_path`, attempts incremental work-product reuse, prefetches MIR/exported-symbol queries when threaded, and then runs metadata encoding inside a dep-graph task.

`with_encode_metadata_header` creates the file encoder, writes `METADATA_HEADER` plus a placeholder root position, initializes `EncodeContext`, writes the rustc version string at a predictable position, invokes the encoding closure, finalizes the file, and patches the root position into the header.

`encode_crate_root` orchestrates the actual metadata layout. It records stats, encodes crate-level sections, def-path table, traits, impls, incoherent impls, MIR, def IDs, interpreter allocations, proc macro data, lazy tables, debugger visualizers, exportable items, exported symbols, hygiene, def-path-hash map, source map, target modifiers, denied partial mitigations, and finally a lazy `CrateRoot`.

`encode_def_ids` walks all local `DefId`s for non-proc-macro crates. For each definition it records `def_kind` and conditionally records spans, attributes, expansion IDs, codegen attrs, visibility, stability, variances, signatures, generics/predicates, type, constness, asyncness, intrinsic data, trait data, associated item data, coroutine data, static initializers, ADT/module/macro details, opaque type bounds/origin, anon const kind, type-const payloads, RPITIT data, and doc-link data.

`encode_mir` serializes CTFE MIR and/or optimized MIR according to `should_encode_mir`. It also records cross-crate inlinability, closure saved variable names, coroutine witnesses, trivial consts, abstract consts, const qualifs, rendered const strings, promoted MIR, and optionally deduced parameter attributes.

`encode_proc_macros` handles the reduced metadata shape for proc-macro crates. It records crate-root information, proc-macro declarations, quoted spans, def keys adjusted into macro namespace names, macro kinds, spans, attrs, visibility, and stability.

`encode_source_map` runs last because span encoding discovers which source files are needed. It serializes only required source files, normalizes real filenames for crate metadata, assigns stable source-file IDs, and handles proc-macro source-file crate numbers specially.

## Dependencies

The encoder depends on `TyCtxt` queries throughout `rustc_middle`: generics, predicates, type/signature, MIR, trait impls, reachability, exported symbols, ADTs, visibility, stability, lang items, native libraries, dependency formats, and source-map access.

It uses `rustc_span` for `SpanEncoder`, `SpanData`, hygiene encoding, symbols, source files, remapped filenames, and stable source-file IDs.

It depends on table definitions from `mod.rs` and `TableBuilder` from `table`, plus `DefPathHashMapRef` for raw def-path-hash map serialization.

It uses parallel helpers `par_join` and `par_for_each_in` only for prefetching performance, not for correctness.

File writing depends on `opaque::FileEncoder`, `File`, `Seek`, `Write`, `Mmap`, `MmapMut`, and `MaybeTempDir`.

## Integration points

`mod.rs` publicly reexports `encode_metadata`, `EncodedMetadata`, and `rendered_const`, and calls `encoder::provide` from `rmeta::provide`.

The encoded `CrateRoot`, `LazyTables`, `SpanTag`, symbol tags, and lazy offset scheme must match `decoder.rs` exactly.

The `TableBuilders` generated in `mod.rs` define the table fields that `encode_def_ids`, `encode_mir`, and proc-macro encoding populate. `decoder/cstore_impl.rs` later exposes these same table names as extern query providers.

The incremental compilation path uses `metadata_dep_node`, `WorkProductId::from_cgu_name("metadata")`, and saved work products to reuse unchanged metadata.

`rendered_const` is used by `encode_mir` to store a compact textual fallback for const expressions.

## Risks

The lazy encoding scheme is order-sensitive. `emit_lazy_distance` asserts lazy references are emitted in the same order their payloads were written; changing `CrateRoot` field order or encode order can break decoding.

The `should_encode_*` predicates must stay aligned with decoder/query expectations. Omitting a table entry for a `DefKind` that downstream queries assume exists leads to panics in `decoder.rs` or `cstore_impl.rs`.

Proc-macro crates intentionally omit much normal metadata and avoid serializing foreign `CrateNum`s. Any new metadata path used for proc macros must respect that no dependency crate map may be available during proc-macro metadata decoding.

Span/source-map encoding is correctness-critical for diagnostics, debuginfo, and hygiene. It must encode local versus foreign spans consistently with decoder rebasing, and source-map encoding must occur after all span-producing metadata.

The metadata format has many compact encodings: symbol shorthands, span shorthands, lazy distances, table element widths, def-path hash local parts, and raw def-path-hash map bytes. These save space but increase compatibility risk.

Incremental work-product reuse must only happen when the metadata dep-node is green. Incorrect reuse would propagate stale crate metadata to downstream compilations.

## Test/build signals

A broad compiler test matrix is needed: normal libraries, proc-macro crates, crates with generic/inlinable functions, const evaluation, ADTs, trait impls/specialization, RPITITs, coroutine/async code, reexports, doc links, native libraries, foreign modules, lang items, and exported symbols.

Incremental tests exercise metadata work-product reuse, metadata dep-node hashing, def-path hashes, and expansion hashes.

`-Z meta-stats` exercises section accounting and the full metadata file rewind/count path.

Check-only builds and codegen builds differ in MIR encoding. Tests should include both because optimized MIR is skipped unless codegen/reachability/inlining conditions require it.

Metadata compatibility depends on `METADATA_HEADER`, `METADATA_VERSION`, and the version string written by `with_encode_metadata_header`.
