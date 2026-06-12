# Research: sources/rust/tests/rustdoc-json/reexport/reexport_of_hidden.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for reexport of hidden. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `Hidden`, module `submodule`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(hidden)]`.
- Imports/re-exports: `use submodule::Hidden as UsedHidden`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ compile-flags: --document-hidden-items`, `//@ has "$.index[*].inner.use.name" '"UsedHidden"'`, `//@ has "$.index[*].name" '"Hidden"'`.
- Source-level dependencies/imports: `use submodule::Hidden as UsedHidden`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(hidden)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- Visible harness directives include `//@ compile-flags: --document-hidden-items`, `//@ has "$.index[*].inner.use.name" '"UsedHidden"'`, `//@ has "$.index[*].name" '"Hidden"'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
