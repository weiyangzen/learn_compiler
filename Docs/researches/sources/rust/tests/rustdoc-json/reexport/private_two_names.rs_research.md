# Research: sources/rust/tests/rustdoc-json/reexport/private_two_names.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for private two names. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: First re-export; Second re-export.

## Important APIs/Data Structures
- Declared Rust surface: struct `Color`, module `style`.
- Imports/re-exports: `use style::Color`, `use style::Color as Colour`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ !has "$.index[?(@.name=='style')]"`, `//@ set color_struct_id = "$.index[?(@.inner.struct && @.name=='Color')].id"`, `//@ is "$.index[?(@.docs=='First re-export')].inner.use.id" $color_struct_id`, `//@ is "$.index[?(@.docs=='First re-export')].inner.use.name" \"Color\"`, `//@ set color_export_id = "$.index[?(@.docs=='First re-export')].id"`, `//@ is "$.index[?(@.docs=='Second re-export')].inner.use.id" $color_struct_id`, `//@ is "$.index[?(@.docs=='Second re-export')].inner.use.name" \"Colour\"`, `//@ set colour_export_id = "$.index[?(@.docs=='Second re-export')].id"`.
- Source-level dependencies/imports: `use style::Color`, `use style::Color as Colour`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 21 lines, read directly from the listed source file.
- Visible harness directives include `//@ !has "$.index[?(@.name=='style')]"`, `//@ set color_struct_id = "$.index[?(@.inner.struct && @.name=='Color')].id"`, `//@ is "$.index[?(@.docs=='First re-export')].inner.use.id" $color_struct_id`, `//@ is "$.index[?(@.docs=='First re-export')].inner.use.name" \"Color\"`, `//@ set color_export_id = "$.index[?(@.docs=='First re-export')].id"`, `//@ is "$.index[?(@.docs=='Second re-export')].inner.use.id" $color_struct_id`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
