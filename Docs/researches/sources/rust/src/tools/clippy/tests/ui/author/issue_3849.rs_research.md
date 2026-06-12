# Research: sources/rust/src/tools/clippy/tests/ui/author/issue_3849.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `author` scenario. It belongs to the author lint/helper tests and supplies syntax patterns used to validate generated lint-authoring output.

## Important APIs/Data Structures
- `functions: \`main\``
- `consts/statics: \`ZPTR\``
- `crate/item attributes include \`allow(dead_code)\`, \`allow(clippy::zero_ptr)\`, \`allow(clippy::transmute_ptr_to_ref)\`, \`allow(clippy::transmuting_null, clippy::missing_transmute_annotations)\`, \`clippy::author\``
- `lint/config focus inferred as \`clippy::zero_ptr\`, \`clippy::transmute_ptr_to_ref\`, \`clippy::transmuting_null\`, \`clippy::missing_transmute_annotations\`, \`clippy::author\`, \`author\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Unsafe or assembly syntax is part of the fixture, requiring target/feature gating to keep diagnostics deterministic.`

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
- `path: sources/rust/src/tools/clippy/tests/ui/author/issue_3849.rs`
- `extension: .rs`
- `line_count: 16`
- `byte_count: 396`
- `functions: main`
- `consts/statics: ZPTR`
