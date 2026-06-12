# Research: sources/rust/tests/rustdoc-json/enums/discriminant/basic.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for basic. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: enum `Ordering`.
- Attributes that affect rustdoc/compiler behavior: `#[repr(i8)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='Less')].inner.variant.discriminant.expr" '"-1"'`, `//@ is "$.index[?(@.name=='Less')].inner.variant.discriminant.value" '"-1"'`, `//@ is "$.index[?(@.name=='Equal')].inner.variant.discriminant.expr" '"0"'`, `//@ is "$.index[?(@.name=='Equal')].inner.variant.discriminant.value" '"0"'`, `//@ is "$.index[?(@.name=='Greater')].inner.variant.discriminant.expr" '"1"'`, `//@ is "$.index[?(@.name=='Greater')].inner.variant.discriminant.value" '"1"'`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[repr(i8)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 12 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='Less')].inner.variant.discriminant.expr" '"-1"'`, `//@ is "$.index[?(@.name=='Less')].inner.variant.discriminant.value" '"-1"'`, `//@ is "$.index[?(@.name=='Equal')].inner.variant.discriminant.expr" '"0"'`, `//@ is "$.index[?(@.name=='Equal')].inner.variant.discriminant.value" '"0"'`, `//@ is "$.index[?(@.name=='Greater')].inner.variant.discriminant.expr" '"1"'`, `//@ is "$.index[?(@.name=='Greater')].inner.variant.discriminant.value" '"1"'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
