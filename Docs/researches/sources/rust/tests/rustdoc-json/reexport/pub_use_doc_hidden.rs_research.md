# Research: sources/rust/tests/rustdoc-json/reexport/pub_use_doc_hidden.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for pub use doc hidden. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: not here.

## Important APIs/Data Structures
- Declared Rust surface: struct `RepeatN`, module `repeat_n`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(hidden)]`.
- Imports/re-exports: `use repeat_n::RepeatN`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ count "$.index[?(@.name=='pub_use_doc_hidden')].inner.items[*]" 0`, `//@ !has "$.index[?(@.docs == 'not here')]"`.
- Source-level dependencies/imports: `use repeat_n::RepeatN`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(hidden)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 13 lines, read directly from the listed source file.
- Visible harness directives include `//@ count "$.index[?(@.name=='pub_use_doc_hidden')].inner.items[*]" 0`, `//@ !has "$.index[?(@.docs == 'not here')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
