# Research: sources/rust/src/tools/clippy/tests/ui-toml/struct_excessive_bools/test.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `struct excessive bools` scenario.

## Important APIs/Data Structures
- `functions: \`main\``
- `structs: \`S\`, \`Foo\``
- `crate/item attributes include \`warn(clippy::struct_excessive_bools)\``
- `lint/config focus inferred as \`clippy::struct_excessive_bools\`, \`struct_excessive_bools\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/struct_excessive_bools/test.rs`
- `extension: .rs`
- `line_count: 10`
- `byte_count: 127`
- `functions: main`
- `structs: S, Foo`
