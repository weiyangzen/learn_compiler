# Research: sources/rust/tests/rustdoc-json/enums/doc_link_to_foreign_variant.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for doc link to foreign variant. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: The purpose of this test it to have a link to [a foreign variant](Red)..

## Important APIs/Data Structures
- Imports/re-exports: `use color::Color::Red`, `extern crate color`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ aux-build: color.rs`, `//@ set red = "$.index[?(@.inner.module.is_crate)].links.Red"`, `//@ !has "$.index[?(@.name == 'Red')]"`, `//@ !has "$.index[?(@.name == 'Color')]"`.
- Source-level dependencies/imports: `use color::Color::Red`, `extern crate color`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 11 lines, read directly from the listed source file.
- Visible harness directives include `//@ aux-build: color.rs`, `//@ set red = "$.index[?(@.inner.module.is_crate)].links.Red"`, `//@ !has "$.index[?(@.name == 'Red')]"`, `//@ !has "$.index[?(@.name == 'Color')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
