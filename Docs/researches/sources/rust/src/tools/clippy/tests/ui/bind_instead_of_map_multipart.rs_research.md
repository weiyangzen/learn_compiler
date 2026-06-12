# Research: sources/rust/src/tools/clippy/tests/ui/bind_instead_of_map_multipart.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `bind instead of map multipart` scenario.

## Important APIs/Data Structures
- `functions: \`main\`, \`hard_example\`, \`foo\`, \`macro_example\``
- `macros: \`m\``
- `crate/item attributes include \`deny(clippy::bind_instead_of_map)\`, \`allow(clippy::blocks_in_conditions)\``
- `macro invocations include \`println\`, \`m\``
- `lint/config focus inferred as \`clippy::bind_instead_of_map\`, \`clippy::blocks_in_conditions\`, \`bind_instead_of_map_multipart\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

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

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/bind_instead_of_map_multipart.rs`
- `extension: .rs`
- `line_count: 66`
- `byte_count: 1805`
- `functions: main, hard_example, foo, macro_example`
- `macros: m`
