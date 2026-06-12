# Research: sources/rust/tests/rustdoc-json/reexport/reexport_method_from_private_module.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for reexport method from private module. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: impl S.

## Important APIs/Data Structures
- Declared Rust surface: function `is_present`, function `hidden_fn`, function `hidden_impl`, struct `S`, module `private_mod`, impl block for `S`.
- Attributes that affect rustdoc/compiler behavior: `#[doc(hidden)]`.
- Imports/re-exports: `use private_mod::*`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set impl_S = "$.index[?(@.docs=='impl S')].id"`, `//@ has "$.index[?(@.name=='S')].inner.struct.impls[*]" $impl_S`, `//@ set is_present = "$.index[?(@.name=='is_present')].id"`, `//@ is "$.index[?(@.docs=='impl S')].inner.impl.items[*]" $is_present`, `//@ !has "$.index[?(@.name=='hidden_impl')]"`, `//@ !has "$.index[?(@.name=='hidden_fn')]"`.
- Source-level dependencies/imports: `use private_mod::*`.
- Compiler/rustdoc attributes are dependencies on feature gates or output metadata: `#[doc(hidden)]`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Attribute or edition changes can alter both compiler acceptance and rustdoc metadata serialization.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 28 lines, read directly from the listed source file.
- Visible harness directives include `//@ set impl_S = "$.index[?(@.docs=='impl S')].id"`, `//@ has "$.index[?(@.name=='S')].inner.struct.impls[*]" $impl_S`, `//@ set is_present = "$.index[?(@.name=='is_present')].id"`, `//@ is "$.index[?(@.docs=='impl S')].inner.impl.items[*]" $is_present`, `//@ !has "$.index[?(@.name=='hidden_impl')]"`, `//@ !has "$.index[?(@.name=='hidden_fn')]"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
