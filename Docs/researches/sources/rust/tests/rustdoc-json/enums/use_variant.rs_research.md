# Research: sources/rust/tests/rustdoc-json/enums/use_variant.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON enum coverage for use variant. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: enum `AlwaysNone`.
- Imports/re-exports: `use AlwaysNone::None`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set AlwaysNone = "$.index[?(@.name == 'AlwaysNone')].id"`, `//@ set None = "$.index[?(@.name == 'None')].id"`, `//@ is "$.index[?(@.name == 'AlwaysNone')].inner.enum.variants[*]" $None`, `//@ set use_None = "$.index[?(@.inner.use)].id"`, `//@ is "$.index[?(@.inner.use)].inner.use.id" $None`, `//@ ismany "$.index[?(@.name == 'use_variant')].inner.module.items[*]" $AlwaysNone $use_None`.
- Source-level dependencies/imports: `use AlwaysNone::None`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 12 lines, read directly from the listed source file.
- Visible harness directives include `//@ set AlwaysNone = "$.index[?(@.name == 'AlwaysNone')].id"`, `//@ set None = "$.index[?(@.name == 'None')].id"`, `//@ is "$.index[?(@.name == 'AlwaysNone')].inner.enum.variants[*]" $None`, `//@ set use_None = "$.index[?(@.inner.use)].id"`, `//@ is "$.index[?(@.inner.use)].inner.use.id" $None`, `//@ ismany "$.index[?(@.name == 'use_variant')].inner.module.items[*]" $AlwaysNone $use_None`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
