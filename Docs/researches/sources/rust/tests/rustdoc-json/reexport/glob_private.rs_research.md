# Research: sources/rust/tests/rustdoc-json/reexport/glob_private.rs

## Purpose
This Rust source is a rustdoc JSON test for rustdoc JSON re-export coverage for glob private. It combines a small crate with inline JSON-path assertions that verify the shape of rustdoc JSON output.
Doc comments in the fixture include: Mod2 re-export; Mod1 re-export.

## Important APIs/Data Structures
- Declared Rust surface: struct `Mod2Public`, struct `Mod2Private`, struct `Mod1Public`, struct `Mod1Private`, module `mod1`, module `mod2`.
- Imports/re-exports: `use self::mod2::*`, `use mod1::*`.

## Control Flow
- Compiletest invokes rustdoc with JSON output enabled for this crate, then evaluates the `// @...` assertions against the produced JSON document.
- The leading directives configure compile flags, auxiliary crates, revisions, or expected pass/fail status before assertions are checked.
- The Rust items themselves usually have no runtime path; their type signatures and attributes are the input graph rustdoc serializes.

## Dependencies
- Compiletest directives: `//@ edition:2018`, `//@ is "$.index[?(@.name=='mod1')].inner.module.is_stripped" "true"`, `//@ is "$.index[?(@.name=='mod2')].inner.module.is_stripped" "true"`, `//@ set m2pub_id = "$.index[?(@.name=='Mod2Public')].id"`, `//@ !has "$.index[?(@.name=='Mod2Private')]"`, `//@ set mod2_use_id = "$.index[?(@.docs=='Mod2 re-export')].id"`, `//@ is "$.index[?(@.docs=='Mod2 re-export')].inner.use.name" \"mod2\"`, `//@ set m1pub_id = "$.index[?(@.name=='Mod1Public')].id"`.
- Source-level dependencies/imports: `use self::mod2::*`, `use mod1::*`.

## Integration Points
- Feeds the rustdoc JSON backend and compiletest JSON assertion runner; assertion comments are the contract with the generated JSON schema.

## Risks
- Because the file is a minimized rustdoc fixture, seemingly unused items, odd names, visibility, attributes, and signatures may be intentional test inputs and should not be simplified casually.
- Re-export/import paths are part of the expected documentation surface; changing them can affect item IDs, paths, and deduplication.

## Test/Build Signals
- File size signal: 32 lines, read directly from the listed source file.
- Visible harness directives include `//@ edition:2018`, `//@ is "$.index[?(@.name=='mod1')].inner.module.is_stripped" "true"`, `//@ is "$.index[?(@.name=='mod2')].inner.module.is_stripped" "true"`, `//@ set m2pub_id = "$.index[?(@.name=='Mod2Public')].id"`, `//@ !has "$.index[?(@.name=='Mod2Private')]"`, `//@ set mod2_use_id = "$.index[?(@.docs=='Mod2 re-export')].id"`.
- A passing signal is successful rustdoc JSON generation plus all inline `// @...` JSON assertions matching the emitted document.
