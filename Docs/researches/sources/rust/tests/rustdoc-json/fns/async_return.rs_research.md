# Research: sources/rust/tests/rustdoc-json/fns/async_return.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON function signature coverage for async return. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: function `get_int`, function `get_int_async`, function `get_int_future`, function `get_int_future_async`.
- Imports/re-exports: `use std::future::Future`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ edition:2021`, `//@ is "$.index[?(@.name=='get_int')].inner.function.sig.output.primitive" \"i32\"`, `//@ is "$.index[?(@.name=='get_int')].inner.function.header.is_async" false`, `//@ is "$.index[?(@.name=='get_int_async')].inner.function.sig.output.primitive" \"i32\"`, `//@ is "$.index[?(@.name=='get_int_async')].inner.function.header.is_async" true`, `//@ is "$.index[?(@.name=='get_int_future')].inner.function.sig.output.impl_trait[0].trait_bound.trait.path" '"Future"'`, `//@ is "$.index[?(@.name=='get_int_future')].inner.function.sig.output.impl_trait[0].trait_bound.trait.args.angle_bracketed.constraints[0].name" '"Output"'`, `//@ is "$.index[?(@.name=='get_int_future')].inner.function.sig.output.impl_trait[0].trait_bound.trait.args.angle_bracketed.constraints[0].binding.equality.type.primitive"  \"i32\"`.
- Source-level dependencies/imports: `use std::future::Future`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 33 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition:2021`, `//@ is "$.index[?(@.name=='get_int')].inner.function.sig.output.primitive" \"i32\"`, `//@ is "$.index[?(@.name=='get_int')].inner.function.header.is_async" false`, `//@ is "$.index[?(@.name=='get_int_async')].inner.function.sig.output.primitive" \"i32\"`, `//@ is "$.index[?(@.name=='get_int_async')].inner.function.header.is_async" true`, `//@ is "$.index[?(@.name=='get_int_future')].inner.function.sig.output.impl_trait[0].trait_bound.trait.path" '"Future"'`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
