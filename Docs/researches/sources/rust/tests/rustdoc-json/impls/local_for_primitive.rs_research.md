# Research: sources/rust/tests/rustdoc-json/impls/local_for_primitive.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON impl coverage for local for primitive. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: local for bool.

## Important APIs/Data Structures
- Declared Rust surface: trait `Local`, impl block for `Local for bool`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set local = "$.index[?(@.name=='Local')]"`, `//@ set impl = "$.index[?(@.docs=='local for bool')].id"`, `//@ is "$.index[?(@.name=='Local')].inner.trait.implementations[*]" $impl`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 7 lines, read directly from the listed source file.
- Visible harness directives include `//@ set local = "$.index[?(@.name=='Local')]"`, `//@ set impl = "$.index[?(@.docs=='local for bool')].id"`, `//@ is "$.index[?(@.name=='Local')].inner.trait.implementations[*]" $impl`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
