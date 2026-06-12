# Research: sources/rust/src/tools/clippy/tests/ui-toml/good_toml_no_false_negatives/conf_no_false_negatives.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `conf no false negatives` scenario. Harness directives such as `check-pass` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `lint/config focus inferred as \`conf_no_false_negatives\``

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
- `Compiletest directives must still be honored: \`check-pass\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/good_toml_no_false_negatives/conf_no_false_negatives.rs`
- `extension: .rs`
- `line_count: 2`
- `byte_count: 27`
- `functions: main`
