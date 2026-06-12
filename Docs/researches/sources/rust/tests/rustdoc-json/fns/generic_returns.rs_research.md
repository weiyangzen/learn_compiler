# Research: sources/rust/tests/rustdoc-json/fns/generic_returns.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON function signature coverage for generic returns. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `get_foo`, struct `Fooer`, trait `Foo`, impl block for `Foo for Fooer`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ count "$.index[?(@.name=='generic_returns')].inner.module.items[*]" 2`, `//@ set foo = "$.index[?(@.name=='Foo')].id"`, `//@ is "$.index[?(@.name=='get_foo')].inner.function.sig.inputs" []`, `//@ count "$.index[?(@.name=='get_foo')].inner.function.sig.output.impl_trait[*]" 1`, `//@ is "$.index[?(@.name=='get_foo')].inner.function.sig.output.impl_trait[0].trait_bound.trait.id" $foo`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 15 lines, read directly from the listed source file.
- Visible harness directives include `//@ count "$.index[?(@.name=='generic_returns')].inner.module.items[*]" 2`, `//@ set foo = "$.index[?(@.name=='Foo')].id"`, `//@ is "$.index[?(@.name=='get_foo')].inner.function.sig.inputs" []`, `//@ count "$.index[?(@.name=='get_foo')].inner.function.sig.output.impl_trait[*]" 1`, `//@ is "$.index[?(@.name=='get_foo')].inner.function.sig.output.impl_trait[0].trait_bound.trait.id" $foo`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
