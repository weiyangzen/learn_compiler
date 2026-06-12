# Research: sources/rust/tests/rustdoc-json/reexport/doc_inline_external_crate.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for doc inline external crate. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Attributes that affect rustdoc/compiler behavior: `#[doc(inline)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ aux-build: enum_with_discriminant.rs`, `//@ !has '$.index[?(@.docs == "Should not be inlined")]'`, `//@ has '$.index[?(@.name == "enum_with_discriminant")].inner.extern_crate'`, `//@ set enum_with_discriminant = '$.index[?(@.name == "enum_with_discriminant")].id'`, `//@ is '$.index[?(@.name == "doc_inline_external_crate")].inner.module.items[*]' $enum_with_discriminant`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(inline)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- Visible harness directives include `//@ aux-build: enum_with_discriminant.rs`, `//@ !has '$.index[?(@.docs == "Should not be inlined")]'`, `//@ has '$.index[?(@.name == "enum_with_discriminant")].inner.extern_crate'`, `//@ set enum_with_discriminant = '$.index[?(@.name == "enum_with_discriminant")].id'`, `//@ is '$.index[?(@.name == "doc_inline_external_crate")].inner.module.items[*]' $enum_with_discriminant`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
