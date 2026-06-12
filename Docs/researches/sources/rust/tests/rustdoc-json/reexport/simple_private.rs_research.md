# Research: sources/rust/tests/rustdoc-json/reexport/simple_private.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for simple private. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.

## Important APIs/Data Structures
- Declared Rust surface: struct `Public`, module `inner`.
- Imports/re-exports: `use inner::Public`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ edition:2018`, `//@ !has "$.index[?(@.name=='inner')]"`, `//@ set pub_id = "$.index[?(@.name=='Public')].id"`, `//@ is "$.index[?(@.inner.use)].inner.use.name" \"Public\"`, `//@ is "$.index[?(@.inner.use)].inner.use.id" $pub_id`, `//@ set use_id = "$.index[?(@.inner.use)].id"`, `//@ ismany "$.index[?(@.name=='simple_private')].inner.module.items[*]" $use_id`, `//@ has  "$.paths[?(@.kind=='module')].path" '["simple_private"]'`.
- Source-level dependencies/imports: `use inner::Public`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 20 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition:2018`, `//@ !has "$.index[?(@.name=='inner')]"`, `//@ set pub_id = "$.index[?(@.name=='Public')].id"`, `//@ is "$.index[?(@.inner.use)].inner.use.name" \"Public\"`, `//@ is "$.index[?(@.inner.use)].inner.use.id" $pub_id`, `//@ set use_id = "$.index[?(@.inner.use)].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
