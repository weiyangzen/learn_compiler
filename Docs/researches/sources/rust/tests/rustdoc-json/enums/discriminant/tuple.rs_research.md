# Research: sources/rust/tests/rustdoc-json/enums/discriminant/tuple.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for tuple. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: enum `Foo`.
- Attributes that affect rustdoc/compiler behavior: `#[repr(u32)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='Foo')].attrs[*].repr.int" '"u32"'`, `//@ is    "$.index[?(@.name=='Tuple')].inner.variant.discriminant" null`, `//@ count "$.index[?(@.name=='Tuple')].inner.variant.kind.tuple[*]" 0`, `//@ is    "$.index[?(@.name=='TupleWithDiscr')].inner.variant.discriminant" '{"expr": "1", "value": "1"}'`, `//@ count "$.index[?(@.name=='TupleWithDiscr')].inner.variant.kind.tuple[*]" 1`, `//@ is    "$.index[?(@.name=='TupleWithBinDiscr')].inner.variant.discriminant" '{"expr": "0b10", "value": "2"}'`, `//@ count "$.index[?(@.name=='TupleWithBinDiscr')].inner.variant.kind.tuple[*]" 2`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[repr(u32)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 13 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='Foo')].attrs[*].repr.int" '"u32"'`, `//@ is    "$.index[?(@.name=='Tuple')].inner.variant.discriminant" null`, `//@ count "$.index[?(@.name=='Tuple')].inner.variant.kind.tuple[*]" 0`, `//@ is    "$.index[?(@.name=='TupleWithDiscr')].inner.variant.discriminant" '{"expr": "1", "value": "1"}'`, `//@ count "$.index[?(@.name=='TupleWithDiscr')].inner.variant.kind.tuple[*]" 1`, `//@ is    "$.index[?(@.name=='TupleWithBinDiscr')].inner.variant.discriminant" '{"expr": "0b10", "value": "2"}'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
