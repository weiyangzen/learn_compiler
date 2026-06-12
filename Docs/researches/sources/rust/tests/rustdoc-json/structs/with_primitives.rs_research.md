# Research: sources/rust/tests/rustdoc-json/structs/with_primitives.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON struct coverage for with primitives. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `WithPrimitives`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='WithPrimitives')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='WithPrimitives')].inner.struct"`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.generics.params[0].name" \"\'a\"`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.generics.params[0].kind.lifetime.outlives" []`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.kind.plain.has_stripped_fields" true`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.kind.plain.fields" []`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 10 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='WithPrimitives')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='WithPrimitives')].inner.struct"`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.generics.params[0].name" \"\'a\"`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.generics.params[0].kind.lifetime.outlives" []`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.kind.plain.has_stripped_fields" true`, `//@ is "$.index[?(@.name=='WithPrimitives')].inner.struct.kind.plain.fields" []`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
