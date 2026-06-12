# Research: sources/rust/tests/rustdoc-json/primitives/local_primitive.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for local primitive. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Link to [i32][prim@i32] [i64][prim@i64].

## Important APIs/Data Structures
- Declared Rust surface: module `prim_i32`.
- Attributes that affect rustdoc/compiler behavior: `#[rustc_doc_primitive = "i32"]`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set local_i32 = "$.index[?(@.name=='i32')].id"`, `//@ has "$.index[?(@.name=='local_primitive')]"`, `//@ ismany "$.index[?(@.name=='local_primitive')].inner.module.items[*]" $local_i32`, `//@ is "$.index[?(@.name=='local_primitive')].links['prim@i32']" $local_i32`, `//@ !has "$.index[?(@.name=='prim_i32')]"`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[rustc_doc_primitive = "i32"]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.

## Test/Build Signals
- File size signal: 21 lines, read directly from the listed source file.
- Visible harness directives include `//@ set local_i32 = "$.index[?(@.name=='i32')].id"`, `//@ has "$.index[?(@.name=='local_primitive')]"`, `//@ ismany "$.index[?(@.name=='local_primitive')].inner.module.items[*]" $local_i32`, `//@ is "$.index[?(@.name=='local_primitive')].links['prim@i32']" $local_i32`, `//@ !has "$.index[?(@.name=='prim_i32')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
