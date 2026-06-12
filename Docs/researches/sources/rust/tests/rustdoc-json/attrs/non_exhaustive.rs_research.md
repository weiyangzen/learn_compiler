# Research: sources/rust/tests/rustdoc-json/attrs/non_exhaustive.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON attribute coverage for non exhaustive. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `MyStruct`, enum `MyEnum`, enum `NonExhaustiveVariant`.
- Attributes that affect rustdoc/compiler behavior: `#[non_exhaustive]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='MyEnum')].attrs" '["non_exhaustive"]'`, `//@ is "$.index[?(@.name=='Variant')].attrs" '["non_exhaustive"]'`, `//@ is "$.index[?(@.name=='MyStruct')].attrs" '["non_exhaustive"]'`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[non_exhaustive]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 19 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='MyEnum')].attrs" '["non_exhaustive"]'`, `//@ is "$.index[?(@.name=='Variant')].attrs" '["non_exhaustive"]'`, `//@ is "$.index[?(@.name=='MyStruct')].attrs" '["non_exhaustive"]'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
