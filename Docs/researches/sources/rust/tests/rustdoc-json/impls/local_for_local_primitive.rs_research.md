# Research: sources/rust/tests/rustdoc-json/impls/local_for_local_primitive.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON impl coverage for local for local primitive. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Local for bool; Boolean docs.

## Important APIs/Data Structures
- Declared Rust surface: trait `Local`, module `prim_bool`, impl block for `Local for bool`.
- Attributes that affect rustdoc/compiler behavior: `#[rustc_doc_primitive = "bool"]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set Local = "$.index[?(@.name=='Local')].id"`, `//@ is "$.index[?(@.docs=='Local for bool')].inner.impl.trait.id" $Local`, `//@ is "$.index[?(@.docs=='Local for bool')].inner.impl.for.primitive" '"bool"'`, `//@ set impl =  "$.index[?(@.docs=='Local for bool')].id"`, `//@ is "$.index[?(@.name=='Local')].inner.trait.implementations[*]" $impl`, `//@ has "$.index[?(@.name=='bool')]"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[rustc_doc_primitive = "bool"]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 18 lines, read directly from the listed source file.
- Visible harness directives include `//@ set Local = "$.index[?(@.name=='Local')].id"`, `//@ is "$.index[?(@.docs=='Local for bool')].inner.impl.trait.id" $Local`, `//@ is "$.index[?(@.docs=='Local for bool')].inner.impl.for.primitive" '"bool"'`, `//@ set impl =  "$.index[?(@.docs=='Local for bool')].id"`, `//@ is "$.index[?(@.name=='Local')].inner.trait.implementations[*]" $impl`, `//@ has "$.index[?(@.name=='bool')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
