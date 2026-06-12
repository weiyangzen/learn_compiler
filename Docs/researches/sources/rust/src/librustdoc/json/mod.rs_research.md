# Research: sources/rust/src/librustdoc/json/mod.rs

## Purpose

This module implements rustdoc's JSON backend. It traverses the cleaned crate, indexes converted JSON items, attaches impl/implementor relationships, and serializes a `rustdoc_json_types::Crate` to either a file or stdout.

## Important APIs and Data Structures

- `JsonRenderer<'tcx>` stores `TyCtxt`, the JSON `index`, optional output directory, shared `Cache`, imported item set, and ID interner.
- `JsonRenderer::init` prepares the renderer and records import targets through `import_finder::get_imports`.
- `get_trait_implementors` and `get_impls` materialize cached impl items and return JSON IDs.
- The `FormatRenderer` impl defines JSON as `DESCR = "json"`, `RUN_ON_MODULE = false`, and `NON_STATIC_FILE_EMIT_TYPE = EmitType::JsonFiles`.
- `serialize_and_write` writes compact JSON through serde and flushes the buffered writer.

## Control Flow

`FormatRenderer::item` flattens nested inner items first, converts the current item, fills impl lists for traits/types/primitives, and inserts the resulting JSON item into the index. Duplicate IDs are tolerated only for selected ignorable item kinds or generic impl inner items. `after_krate` builds the final crate object with root ID, version, privacy flag, path summaries, external crate metadata, target data, index, and format version, then writes it.

## Dependencies

The module depends on `rustdoc_json_types`, rustc `TyCtxt`, `Session`, `DefIdSet`, rustdoc `clean`, `RenderOptions`, `EmitType`, `Cache`, `FormatRenderer`, `PathError`/`Error`, and internal JSON conversion/ID/import helper modules.

## Integration Points

- `lib.rs` selects this renderer for `OutputFormat::Json`.
- `formats/renderer.rs` drives traversal, but JSON disables recursive module hooks and recursively handles inner items inside `item`.
- `formats/cache::Cache` supplies paths, impls, implementors, external crate locations, intra-doc links, privacy state, and crate version.
- `rustdoc_json_types::FORMAT_VERSION` identifies the emitted schema.

## Risks

The index can contain duplicates from reexports and generic impls; the current assertions define where differences are allowed. Primitive impls are specially indexed even when not local, which is necessary for `rustc_doc_primitive` but can surprise locality assumptions. Output path selection derives the filename from the root item name, so missing root data would panic.

## Test and Build Signals

Rustdoc JSON tests cover item indexing, reexports, impl lists, external crates, and output shape. Static size assertions protect performance-sensitive JSON types on 64-bit targets. Serialization errors and file creation errors surface through rustdoc `Error`.
