# Research: sources/rust/src/tools/clippy/tests/ui-toml/replaceable_disallowed_types/replaceable_disallowed_types.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `replaceable disallowed types` scenario.

## Important APIs/Data Structures
- `functions: \`from\`, \`main\``
- `structs: \`String\``
- `impl blocks: \`From<&str> for String\``
- `crate/item attributes include \`warn(clippy::disallowed_types)\`, \`allow(clippy::disallowed_types)\``
- `lint/config focus inferred as \`clippy::disallowed_types\`, \`replaceable_disallowed_types\``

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

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/replaceable_disallowed_types/replaceable_disallowed_types.rs`
- `extension: .rs`
- `line_count: 17`
- `byte_count: 343`
- `functions: from, main`
- `structs: String`
- `impl blocks: From<&str> for String`
