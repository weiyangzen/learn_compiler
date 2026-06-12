# Research: sources/rust/compiler/rustc_metadata/src/rmeta/table.rs

## Purpose

This file implements the compact fixed-width table encoding used by rustc metadata (`rmeta`) for lazy metadata tables. It defines how optional values, enum discriminants, `LazyValue`, `LazyArray`, raw def IDs, flags, booleans, and integer-like fields are represented in byte arrays that can be written into crate metadata and later decoded without full deserialization of unrelated entries.

The central design goal is sparse, random-access metadata: default values encode as all zero bytes and are omitted by `TableBuilder::set`, while non-default entries are written into an `IndexVec` and encoded with the smallest table element width needed after trimming trailing zero bytes.

## Important APIs and Data Structures

- `IsDefault`: a small trait layered over `Default` for deciding whether table entries can be skipped.
- `FixedSizeEncoding`: the core trait for values that can round-trip through a fixed byte array. Implementations include `u64`, `bool`, `AttrFlags`, `Option<RawDefId>`, `Option<LazyValue<T>>`, `LazyArray<T>`, `Option<LazyArray<T>>`, and many enum families.
- `fixed_size_enum!`: generates `FixedSizeEncoding` for `Option<EnumLike>` values, reserving byte zero for `None`.
- `defaulted_enum!`: generates both `FixedSizeEncoding` and `IsDefault` for enum-like values whose first listed case is the default.
- `TableBuilder<I, T>`: accumulates per-index encoded blocks, tracks active width, and emits a `LazyTable<I, T>`.
- `LazyTable<I, T>::get`: performs bounded random access into a `MetaBlob`, reconstructing omitted trailing bytes as zeroes.

The byte-interleaving helpers `encode_interleaved` and `decode_interleaved` are important for pair encodings such as `(position, length)` and `(def index, crate)`, because they expose trailing zero bytes in both components to the width-trimming scheme.

## Control Flow

Encoding starts when metadata construction calls `TableBuilder::set` or `set_some`. `set` first validates in debug builds that all-zero bytes decode to the default value. It ignores default values, ensures the `IndexVec` has storage for the requested index, writes the fixed-size bytes, and updates the global table width based on trailing zero bytes.

`TableBuilder::encode` writes only `width` bytes per block to the `FileEncoder`, then returns a `LazyTable` containing the file position, encoded element width, and logical table length. During decoding, `LazyTable::get` checks bounds, slices `width` bytes for the requested index, pads back to the type's full byte array when necessary, and calls `FixedSizeEncoding::from_bytes`.

## Dependencies

The file depends on `rustc_index::Idx` and `IndexVec`-style indexing through the surrounding `rmeta` module, `FileEncoder` for metadata output, and metadata primitives such as `LazyValue`, `LazyArray`, `LazyTable`, `RawDefId`, `AttrFlags`, `DefKind`, `MacroKinds`, and HIR/AST enum types.

## Integration Points

This code is part of crate metadata serialization and decoding. It is consumed by metadata builders that set per-definition properties and by metadata decoders that lazily retrieve those properties from a `MetaBlob`. The enum mappings are a compatibility contract with metadata layout: adding or changing enum variants such as `DefKind`, `MacroKind`, or coroutine kinds must update the explicit encoding tables.

## Risks

The main risk is layout drift. The manually listed enum encodings must remain synchronized with source enum variants and semantic defaults. `FixedSizeEncoding` relies on the invariant that default values decode from zero bytes; violating it can corrupt sparse table reads. `TableBuilder::set` intentionally cannot reset an existing value back to default, so callers must not rely on default writes overwriting earlier non-default data. Integer casts from positions and lengths also assume values fit into the encoded widths.

## Test and Build Signals

Build-time signals include the enum exhaustiveness checks in the generated matches and the constant assertion that macro-kind combinations remain complete. Debug builds validate the all-zero default invariant and non-default writes. Metadata round-trip tests, incremental compilation tests, and cross-crate query tests are the practical coverage signals because failures here usually surface as missing metadata, bad `DefKind` decoding, or ICEs while loading crate metadata.
