# Research: sources/rust/tests/rustdoc-json/primitives/primitive_type.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for primitive type. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: type alias `PrimNever`, type alias `PrimStr`, type alias `PrimBool`, type alias `PrimChar`, type alias `PrimU8`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='PrimNever')].visibility" \"public\"`, `//@ is "$.index[?(@.name=='PrimNever')].inner.type_alias.type.primitive" \"never\"`, `//@ is "$.index[?(@.name=='PrimStr')].inner.type_alias.type.primitive" \"str\"`, `//@ is "$.index[?(@.name=='PrimBool')].inner.type_alias.type.primitive" \"bool\"`, `//@ is "$.index[?(@.name=='PrimChar')].inner.type_alias.type.primitive" \"char\"`, `//@ is "$.index[?(@.name=='PrimU8')].inner.type_alias.type.primitive" \"u8\"`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 17 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='PrimNever')].visibility" \"public\"`, `//@ is "$.index[?(@.name=='PrimNever')].inner.type_alias.type.primitive" \"never\"`, `//@ is "$.index[?(@.name=='PrimStr')].inner.type_alias.type.primitive" \"str\"`, `//@ is "$.index[?(@.name=='PrimBool')].inner.type_alias.type.primitive" \"bool\"`, `//@ is "$.index[?(@.name=='PrimChar')].inner.type_alias.type.primitive" \"char\"`, `//@ is "$.index[?(@.name=='PrimU8')].inner.type_alias.type.primitive" \"u8\"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
