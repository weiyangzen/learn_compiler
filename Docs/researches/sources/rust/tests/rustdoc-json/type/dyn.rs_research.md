# Research: sources/rust/tests/rustdoc-json/type/dyn.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON type coverage for dyn. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: type alias `SyncIntGen`, type alias `RefFn`, type alias `WeirdOrder`.
- Imports/re-exports: `use std::fmt::Debug`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ count "$.index[?(@.name=='dyn')].inner.module.items[*]" 3`, `//@ set sync_int_gen = "$.index[?(@.name=='SyncIntGen')].id"`, `//@ set ref_fn       = "$.index[?(@.name=='RefFn')].id"`, `//@ set weird_order  = "$.index[?(@.name=='WeirdOrder')].id"`, `//@ ismany "$.index[?(@.name=='dyn')].inner.module.items[*]" $sync_int_gen $ref_fn $weird_order`, `//@ has    "$.index[?(@.name=='SyncIntGen')].inner.type_alias"`, `//@ is    "$.index[?(@.name=='SyncIntGen')].inner.type_alias.generics" '{"params": [], "where_predicates": []}'`, `//@ has    "$.index[?(@.name=='SyncIntGen')].inner.type_alias.type.resolved_path"`.
- Source-level dependencies/imports: `use std::fmt::Debug`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 45 lines, read directly from the listed source file.
- Visible harness directives include `//@ count "$.index[?(@.name=='dyn')].inner.module.items[*]" 3`, `//@ set sync_int_gen = "$.index[?(@.name=='SyncIntGen')].id"`, `//@ set ref_fn       = "$.index[?(@.name=='RefFn')].id"`, `//@ set weird_order  = "$.index[?(@.name=='WeirdOrder')].id"`, `//@ ismany "$.index[?(@.name=='dyn')].inner.module.items[*]" $sync_int_gen $ref_fn $weird_order`, `//@ has    "$.index[?(@.name=='SyncIntGen')].inner.type_alias"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
