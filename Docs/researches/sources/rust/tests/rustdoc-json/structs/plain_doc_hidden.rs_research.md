# Research: sources/rust/tests/rustdoc-json/structs/plain_doc_hidden.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON struct coverage for plain doc hidden. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `Demo`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(hidden)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set x = "$.index[?(@.name=='x')].id"`, `//@ !has "$.index[?(@.name=='y')].id"`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[0]" $x`, `//@ count "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[*]" 1`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.has_stripped_fields" true`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(hidden)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 11 lines, read directly from the listed source file.
- Visible harness directives include `//@ set x = "$.index[?(@.name=='x')].id"`, `//@ !has "$.index[?(@.name=='y')].id"`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[0]" $x`, `//@ count "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[*]" 1`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.has_stripped_fields" true`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
