# Research: sources/rust/tests/rustdoc-json/unions/impl.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON union coverage for impl. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: union `Ux`, trait `Num`, impl block for `Num for Ux`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ is "$.index[?(@.name=='Ux')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='Ux')].inner.union"`, `//@ is "$.index[?(@.name=='Num')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='Num')].inner.trait"`, `//@ count "$.index[?(@.name=='Ux')].inner.union.impls" 1`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 15 lines, read directly from the listed source file.
- Visible harness directives include `//@ is "$.index[?(@.name=='Ux')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='Ux')].inner.union"`, `//@ is "$.index[?(@.name=='Num')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='Num')].inner.trait"`, `//@ count "$.index[?(@.name=='Ux')].inner.union.impls" 1`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
