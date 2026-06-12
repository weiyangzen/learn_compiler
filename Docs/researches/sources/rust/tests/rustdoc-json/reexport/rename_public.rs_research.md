# Research: sources/rust/tests/rustdoc-json/reexport/rename_public.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for rename public. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Re-export.

## Important APIs/Data Structures
- Declared Rust surface: struct `Public`, module `inner`.
- Imports/re-exports: `use inner::Public as NewName`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ edition:2018`, `//@ set inner_id = "$.index[?(@.name=='inner')].id"`, `//@ set public_id = "$.index[?(@.name=='Public')].id"`, `//@ ismany "$.index[?(@.name=='inner')].inner.module.items[*]" $public_id`, `//@ set import_id = "$.index[?(@.docs=='Re-export')].id"`, `//@ !has "$.index[?(@.inner.use.name=='Public')]"`, `//@ is "$.index[?(@.inner.use.name=='NewName')].inner.use.source" \"inner::Public\"`, `//@ ismany "$.index[?(@.name=='rename_public')].inner.module.items[*]" $inner_id $import_id`.
- Source-level dependencies/imports: `use inner::Public as NewName`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 15 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition:2018`, `//@ set inner_id = "$.index[?(@.name=='inner')].id"`, `//@ set public_id = "$.index[?(@.name=='Public')].id"`, `//@ ismany "$.index[?(@.name=='inner')].inner.module.items[*]" $public_id`, `//@ set import_id = "$.index[?(@.docs=='Re-export')].id"`, `//@ !has "$.index[?(@.inner.use.name=='Public')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
