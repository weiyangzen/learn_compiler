# Research: sources/rust/tests/rustdoc-json/keyword.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for keyword. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: this is a test!; hello.

## Important APIs/Data Structures
- Declared Rust surface: module `foo`, module `bar`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(keyword = "match")]`, `#[doc(keyword = "break")]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ !has "$.index[?(@.name=='match')]"`, `//@ has "$.index[?(@.name=='foo')]"`, `//@ !has "$.index[?(@.name=='break')]"`, `//@ !has "$.index[?(@.name=='bar')]"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(keyword = "match")]`, `#[doc(keyword = "break")]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 20 lines, read directly from the listed source file.
- Visible harness directives include `//@ !has "$.index[?(@.name=='match')]"`, `//@ has "$.index[?(@.name=='foo')]"`, `//@ !has "$.index[?(@.name=='break')]"`, `//@ !has "$.index[?(@.name=='bar')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
