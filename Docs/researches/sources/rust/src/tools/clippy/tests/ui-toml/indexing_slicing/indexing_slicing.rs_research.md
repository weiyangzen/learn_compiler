# Research: sources/rust/src/tools/clippy/tests/ui-toml/indexing_slicing/indexing_slicing.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `indexing slicing` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\`, \`test_fn\``
- `crate/item attributes include \`warn(clippy::indexing_slicing)\`, \`allow(clippy::no_effect)\`, \`cfg(test)\`, \`test\``
- `lint/config focus inferred as \`clippy::indexing_slicing\`, \`clippy::no_effect\`, \`indexing_slicing\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `compile-flags : --test`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`compile-flags\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/indexing_slicing/indexing_slicing.rs`
- `extension: .rs`
- `line_count: 20`
- `byte_count: 345`
- `functions: main, test_fn`
