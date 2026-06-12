# Research: sources/rust/src/rustdoc-json-types/lib.rs

## Purpose
This crate defines the public Rust type schema for rustdoc JSON output produced by `--output-format json`.

## Important APIs/Data Structures
`FORMAT_VERSION` is the schema compatibility version and is currently `57`. `Crate` is the root JSON object and contains the root module id, item index, paths, external crates, target metadata, and format version. Major schema types include `Item`, `ItemEnum`, `ItemKind`, `Id`, `Path`, `Type`, `GenericArgs`, `GenericArg`, `Generics`, `WherePredicate`, `GenericBound`, item-specific structs such as `Module`, `Struct`, `Enum`, `Function`, `Trait`, `Impl`, `Use`, `Static`, and metadata types like `Span`, `Visibility`, `Attribute`, and `Deprecation`.

## Control Flow
The file is mostly declarative schema. The main method with control flow is `ItemEnum::item_kind`, which maps data-bearing enum variants to lightweight `ItemKind` values, including mapping procedural macro kinds to macro/attribute/derive item kinds. Conditional compilation switches the hash map implementation and derives rkyv traits with explicit bounds for recursive and co-recursive types.

## Dependencies
The crate uses serde derives, `PathBuf`, optional `rustc_hash::FxHashMap`, and optional `rkyv` derives and validation/serialization bounds.

## Integration Points
Rustdoc serializes instances of these types. External tools consume them and should compare `Crate::format_version` against supported versions. `FxHashMap` is reexported for use in `src/librustdoc`.

## Risks
Every breaking schema change must bump `FORMAT_VERSION`. Recursive type structures require precise rkyv `omit_bounds` and extra bounds; incorrect annotations can cause compile failures or invalid archives. Some fields explicitly have implementation-defined formatting.

## Test/Build Signals
`tests.rs` provides serde/bincode roundtrips and feature-gated rkyv roundtrips. Doctests also cover examples such as `ItemEnum::item_kind`.
