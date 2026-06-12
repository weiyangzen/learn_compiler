# Research: sources/rust/tests/rustdoc-json/structs/plain_all_pub.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON struct coverage for plain all pub. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `Demo`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set x = "$.index[?(@.name=='x')].id"`, `//@ set y = "$.index[?(@.name=='y')].id"`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[0]" $x`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[1]" $y`, `//@ count "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[*]" 2`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.has_stripped_fields" false`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 11 lines, read directly from the listed source file.
- Visible harness directives include `//@ set x = "$.index[?(@.name=='x')].id"`, `//@ set y = "$.index[?(@.name=='y')].id"`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[0]" $x`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[1]" $y`, `//@ count "$.index[?(@.name=='Demo')].inner.struct.kind.plain.fields[*]" 2`, `//@ is "$.index[?(@.name=='Demo')].inner.struct.kind.plain.has_stripped_fields" false`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
