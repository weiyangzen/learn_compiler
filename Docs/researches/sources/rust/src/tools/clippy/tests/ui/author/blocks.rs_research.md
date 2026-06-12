# Research: sources/rust/src/tools/clippy/tests/ui/author/blocks.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `author` scenario. It belongs to the author lint/helper tests and supplies syntax patterns used to validate generated lint-authoring output. Harness directives such as `edition` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `crate/item attributes include \`allow(redundant_semicolons, clippy::no_effect)\`, \`feature(stmt_expr_attributes)\`, \`rustfmt::skip\`, \`clippy::author\`, \`clippy::author\`, \`clippy::author\``
- `lint/config focus inferred as \`clippy::no_effect\`, \`clippy::author\`, \`author\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`

## Dependencies
- `edition :2018`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`edition\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/author/blocks.rs`
- `extension: .rs`
- `line_count: 24`
- `byte_count: 376`
- `functions: main`
