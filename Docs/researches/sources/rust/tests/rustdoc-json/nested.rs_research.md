# Research: sources/rust/tests/rustdoc-json/nested.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for nested. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `L4`, module `l1`, module `l3`.
- Imports/re-exports: `use l3::L4`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ edition:2018`, `//@ compile-flags: --crate-version 1.0.0`, `//@ is "$.crate_version" \"1.0.0\"`, `//@ has "$.index[?(@.name=='nested')].inner.module"`, `//@ is "$.index[?(@.name=='nested')].inner.module.is_crate" true`, `//@ set l1_id = "$.index[?(@.name=='l1')].id"`, `//@ ismany "$.index[?(@.name=='nested')].inner.module.items[*]" $l1_id`, `//@ has "$.index[?(@.name=='l1')].inner.module"`.
- Source-level dependencies/imports: `use l3::L4`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 32 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition:2018`, `//@ compile-flags: --crate-version 1.0.0`, `//@ is "$.crate_version" \"1.0.0\"`, `//@ has "$.index[?(@.name=='nested')].inner.module"`, `//@ is "$.index[?(@.name=='nested')].inner.module.is_crate" true`, `//@ set l1_id = "$.index[?(@.name=='l1')].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
