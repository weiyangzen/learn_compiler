# Research: sources/rust/tests/rustdoc-json/lifetime/outlives.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for outlives. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `foo`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ count "$.index[?(@.name=='foo')].inner.function.generics.params[*]" 3`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.where_predicates" []`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[0].name" \"\'a\"`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[1].name" \"\'b\"`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[2].name" '"T"'`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[0].kind.lifetime.outlives" []`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[1].kind.lifetime.outlives" [\"\'a\"]`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[2].kind.type.default" null`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 16 lines, read directly from the listed source file.
- Visible harness directives include `//@ count "$.index[?(@.name=='foo')].inner.function.generics.params[*]" 3`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.where_predicates" []`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[0].name" \"\'a\"`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[1].name" \"\'b\"`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[2].name" '"T"'`, `//@ is "$.index[?(@.name=='foo')].inner.function.generics.params[0].kind.lifetime.outlives" []`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
