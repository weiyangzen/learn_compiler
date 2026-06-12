# Research: sources/rust/tests/rustdoc-json/enums/tuple_fields_hidden.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for tuple fields hidden. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: enum `EnumWithStrippedTupleVariants`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(hidden)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set 1.1.0 = "$.index[?(@.docs=='1.1.0')].id"`, `//@ set 2.1.0 = "$.index[?(@.docs=='2.1.0')].id"`, `//@ set 2.1.1 = "$.index[?(@.docs=='2.1.1')].id"`, `//@ set 2.2.1 = "$.index[?(@.docs=='2.2.1')].id"`, `//@ set 2.3.0 = "$.index[?(@.docs=='2.3.0')].id"`, `//@ set 3.1.1 = "$.index[?(@.docs=='3.1.1')].id"`, `//@ set 3.1.2 = "$.index[?(@.docs=='3.1.2')].id"`, `//@ set 3.2.0 = "$.index[?(@.docs=='3.2.0')].id"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(hidden)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 80 lines, read directly from the listed source file.
- Visible harness directives include `//@ set 1.1.0 = "$.index[?(@.docs=='1.1.0')].id"`, `//@ set 2.1.0 = "$.index[?(@.docs=='2.1.0')].id"`, `//@ set 2.1.1 = "$.index[?(@.docs=='2.1.1')].id"`, `//@ set 2.2.1 = "$.index[?(@.docs=='2.2.1')].id"`, `//@ set 2.3.0 = "$.index[?(@.docs=='2.3.0')].id"`, `//@ set 3.1.1 = "$.index[?(@.docs=='3.1.1')].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
