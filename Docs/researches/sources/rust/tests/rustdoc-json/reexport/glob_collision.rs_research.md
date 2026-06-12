# Research: sources/rust/tests/rustdoc-json/reexport/glob_collision.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for glob collision. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: m1 re-export; m2 re-export.

## Important APIs/Data Structures
- Declared Rust surface: function `f`, module `m1`, module `m2`.
- Imports/re-exports: `use m1::*`, `use m2::*`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ set m1 = "$.index[?(@.name == 'm1' && @.inner.module)].id"`, `//@ is "$.index[?(@.name == 'm1')].inner.module.items" [0]`, `//@ is "$.index[?(@.name == 'm1')].inner.module.is_stripped" true`, `//@ set m2 = "$.index[?(@.name == 'm2' && @.inner.module)].id"`, `//@ is "$.index[?(@.name == 'm2')].inner.module.items" []`, `//@ is "$.index[?(@.name == 'm2')].inner.module.is_stripped" true`, `//@ set m1_use = "$.index[?(@.docs=='m1 re-export')].id"`, `//@ is "$.index[?(@.inner.use.name=='m1')].inner.use.id" $m1`.
- Source-level dependencies/imports: `use m1::*`, `use m2::*`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 29 lines, read directly from the listed source file.
- Visible harness directives include `//@ set m1 = "$.index[?(@.name == 'm1' && @.inner.module)].id"`, `//@ is "$.index[?(@.name == 'm1')].inner.module.items" [0]`, `//@ is "$.index[?(@.name == 'm1')].inner.module.is_stripped" true`, `//@ set m2 = "$.index[?(@.name == 'm2' && @.inner.module)].id"`, `//@ is "$.index[?(@.name == 'm2')].inner.module.items" []`, `//@ is "$.index[?(@.name == 'm2')].inner.module.is_stripped" true`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
