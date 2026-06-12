# Research: sources/rust/tests/rustdoc-json/trait_alias.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON fixture for trait alias. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `f`, function `g`, trait `StrLike`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set StrLike = "$.index[?(@.name=='StrLike')].id"`, `//@ is "$.index[?(@.name=='StrLike')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='StrLike')].inner.trait_alias"`, `//@ is "$.index[?(@.name=='StrLike')].span.filename" $FILE`, `//@ is "$.index[?(@.name=='f')].inner.function.sig.output.impl_trait[0].trait_bound.trait.id" $StrLike`, `//@ !is "$.index[?(@.name=='g')].inner.function.sig.output.impl_trait[0].trait_bound.trait.id" $StrLike`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.

## Test/Build Signals
- File size signal: 17 lines, read directly from the listed source file.
- Visible harness directives include `//@ set StrLike = "$.index[?(@.name=='StrLike')].id"`, `//@ is "$.index[?(@.name=='StrLike')].visibility" \"public\"`, `//@ has "$.index[?(@.name=='StrLike')].inner.trait_alias"`, `//@ is "$.index[?(@.name=='StrLike')].span.filename" $FILE`, `//@ is "$.index[?(@.name=='f')].inner.function.sig.output.impl_trait[0].trait_bound.trait.id" $StrLike`, `//@ !is "$.index[?(@.name=='g')].inner.function.sig.output.impl_trait[0].trait_bound.trait.id" $StrLike`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
