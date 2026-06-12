# Research: sources/rust/tests/rustdoc-json/structs/with_generics.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON struct coverage for with generics. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `WithGenerics`.
- Imports/re-exports: `use std::collections::HashMap`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='WithGenerics')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='WithGenerics')].inner.struct"`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[0].name" \"T\"`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[0].kind.type.bounds" []`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[1].name" \"U\"`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[1].kind.type.bounds" []`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.kind.plain.has_stripped_fields" true`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.kind.plain.fields" []`.
- Source-level dependencies/imports: `use std::collections::HashMap`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 14 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='WithGenerics')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='WithGenerics')].inner.struct"`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[0].name" \"T\"`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[0].kind.type.bounds" []`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[1].name" \"U\"`, `//@ is "$.index[?(@.name=='WithGenerics')].inner.struct.generics.params[1].kind.type.bounds" []`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
