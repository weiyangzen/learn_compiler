# Research: sources/rust/tests/rustdoc-json/intra-doc-links/foreign_variant.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for foreign variant. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: local impl.

## Important APIs/Data Structures
- Declared Rust surface: struct `Local`, impl block for `enum_variant_in_trait_method::Trait for Local`.
- Imports/re-exports: `extern crate enum_variant_in_trait_method`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ aux-build: enum_variant_in_trait_method.rs`, `//@ !has "$.index[?(@.name == 'Trait')]"`, `//@ !has "$.index[?(@.name == 'method')]"`, `//@ count "$.index[?(@.docs == 'local impl')].inner.items[*]" 0`.
- Source-level dependencies/imports: `extern crate enum_variant_in_trait_method`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 13 lines, read directly from the listed source file.
- Visible harness directives include `//@ aux-build: enum_variant_in_trait_method.rs`, `//@ !has "$.index[?(@.name == 'Trait')]"`, `//@ !has "$.index[?(@.name == 'method')]"`, `//@ count "$.index[?(@.docs == 'local impl')].inner.items[*]" 0`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
