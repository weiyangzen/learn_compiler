# Research: sources/rust/tests/rustdoc-json/reexport/same_type_reexported_more_than_once.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for same type reexported more than once. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: First re-export; Second re-export.

## Important APIs/Data Structures
- Declared Rust surface: trait `Trait`, module `inner`.
- Imports/re-exports: `use inner::Trait`, `use inner::Trait as Reexport`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set trait_id = "$.index[?(@.name=='Trait')].id"`, `//@ set export_id = "$.index[?(@.docs=='First re-export')].id"`, `//@ is "$.index[?(@.inner.use.name=='Trait')].inner.use.id" $trait_id`, `//@ set reexport_id = "$.index[?(@.docs=='Second re-export')].id"`, `//@ is "$.index[?(@.inner.use.name=='Reexport')].inner.use.id" $trait_id`, `//@ ismany "$.index[?(@.name=='same_type_reexported_more_than_once')].inner.module.items[*]" $reexport_id $export_id`.
- Source-level dependencies/imports: `use inner::Trait`, `use inner::Trait as Reexport`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 19 lines, read directly from the listed source file.
- Visible harness directives include `//@ set trait_id = "$.index[?(@.name=='Trait')].id"`, `//@ set export_id = "$.index[?(@.docs=='First re-export')].id"`, `//@ is "$.index[?(@.inner.use.name=='Trait')].inner.use.id" $trait_id`, `//@ set reexport_id = "$.index[?(@.docs=='Second re-export')].id"`, `//@ is "$.index[?(@.inner.use.name=='Reexport')].inner.use.id" $trait_id`, `//@ ismany "$.index[?(@.name=='same_type_reexported_more_than_once')].inner.module.items[*]" $reexport_id $export_id`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
