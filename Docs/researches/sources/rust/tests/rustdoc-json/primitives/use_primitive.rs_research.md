# Research: sources/rust/tests/rustdoc-json/primitives/use_primitive.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for use primitive. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: module `usize`.
- Attributes that affect rustdoc/compiler behavior: `#[rustc_doc_primitive = "usize"]`.
- Imports/re-exports: `use i32 as my_i32`, `use u32`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ edition:2018`, `//@ set local_crate_id = "$.index[?(@.name=='use_primitive')].crate_id"`, `//@ has "$.index[?(@.name=='ilog10')]"`, `//@ !is "$.index[?(@.name=='ilog10')].crate_id" $local_crate_id`, `//@ has "$.index[?(@.name=='checked_add')]"`, `//@ !is "$.index[?(@.name=='checked_add')]" $local_crate_id`, `//@ !has "$.index[?(@.name=='is_ascii_uppercase')]"`, `//@ is "$.index[?(@.inner.use.name=='my_i32')].inner.use.id" null`.
- Source-level dependencies/imports: `use i32 as my_i32`, `use u32`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[rustc_doc_primitive = "usize"]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 19 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition:2018`, `//@ set local_crate_id = "$.index[?(@.name=='use_primitive')].crate_id"`, `//@ has "$.index[?(@.name=='ilog10')]"`, `//@ !is "$.index[?(@.name=='ilog10')].crate_id" $local_crate_id`, `//@ has "$.index[?(@.name=='checked_add')]"`, `//@ !is "$.index[?(@.name=='checked_add')]" $local_crate_id`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
