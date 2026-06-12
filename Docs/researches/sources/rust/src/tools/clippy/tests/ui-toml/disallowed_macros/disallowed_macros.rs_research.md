# Research: sources/rust/src/tools/clippy/tests/ui-toml/disallowed_macros/disallowed_macros.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `disallowed macros` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `structs: \`Derive\`, \`S\`, \`Foo\``
- `traits: \`Y\``
- `impl blocks: \`S\`, \`Y for S\``
- `crate/item attributes include \`allow(unused)\`, \`derive(Serialize)\`, \`derive(Derive)\``
- `macro invocations include \`println\`, \`vec\`, \`macros::expr\`, \`macros::stmt\`, \`macros::pat\`, \`macros::ty\`, \`macros::item\`, \`macros::binop\`, \`eprintln\`, \`macros::attr\``
- `lint/config focus inferred as \`disallowed_macros\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate macros`
- `extern crate proc_macros`
- `use proc_macros::Derive`
- `use serde::Serialize`
- `aux-build :macros.rs`
- `aux-build :proc_macros.rs`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`
- `Macro expansion can hide or shift spans; macro helper changes should be checked against all tests importing this file.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`aux-build\`, \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/disallowed_macros/disallowed_macros.rs`
- `extension: .rs`
- `line_count: 64`
- `byte_count: 1086`
- `functions: main`
- `structs: Derive, S, Foo`
- `traits: Y`
- `impl blocks: S, Y for S`
