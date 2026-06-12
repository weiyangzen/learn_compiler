# Research: sources/rust/tests/rustdoc-json/structs/tuple_pub_priv.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON struct coverage for tuple pub priv. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: field.

## Important APIs/Data Structures
- Declared Rust surface: struct `Demo`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(hidden)]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set field = "$.index[?(@.docs=='field')].id"`, `//@ is    "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[0]" null`, `//@ is    "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[1]" $field`, `//@ is    "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[2]" null`, `//@ count "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[*]" 3`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(hidden)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 13 lines, read directly from the listed source file.
- Visible harness directives include `//@ set field = "$.index[?(@.docs=='field')].id"`, `//@ is    "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[0]" null`, `//@ is    "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[1]" $field`, `//@ is    "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[2]" null`, `//@ count "$.index[?(@.name=='Demo')].inner.struct.kind.tuple[*]" 3`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
