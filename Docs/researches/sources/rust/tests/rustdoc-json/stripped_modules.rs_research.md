# Research: sources/rust/tests/rustdoc-json/stripped_modules.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for stripped modules. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `priv_inner`, function `pub_inner_1`, function `pub_inner_2`, module `no_pub_inner`, module `pub_inner_unreachable`, module `pub_inner_reachable`.
- Imports/re-exports: `use pub_inner_reachable::pub_inner_2`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ !has "$.index[?(@.name=='no_pub_inner')]"`, `//@ !has "$.index[?(@.name=='pub_inner_unreachable')]"`, `//@ !has "$.index[?(@.name=='pub_inner_1')]"`, `//@ !has "$.index[?(@.name=='pub_inner_reachable')]"`, `//@ has "$.index[?(@.name=='pub_inner_2')]"`.
- Source-level dependencies/imports: `use pub_inner_reachable::pub_inner_2`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 18 lines, read directly from the listed source file.
- Visible harness directives include `//@ !has "$.index[?(@.name=='no_pub_inner')]"`, `//@ !has "$.index[?(@.name=='pub_inner_unreachable')]"`, `//@ !has "$.index[?(@.name=='pub_inner_1')]"`, `//@ !has "$.index[?(@.name=='pub_inner_reachable')]"`, `//@ has "$.index[?(@.name=='pub_inner_2')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
