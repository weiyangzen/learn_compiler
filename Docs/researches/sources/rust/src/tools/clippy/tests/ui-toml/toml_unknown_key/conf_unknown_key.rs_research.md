# Research: sources/rust/src/tools/clippy/tests/ui-toml/toml_unknown_key/conf_unknown_key.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `toml unknown key` scenario. Harness directives such as `no-rustfix` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `lint/config focus inferred as \`toml_unknown_key\``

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
- `Compiletest directives must still be honored: \`no-rustfix\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/toml_unknown_key/conf_unknown_key.rs`
- `extension: .rs`
- `line_count: 6`
- `byte_count: 156`
- `functions: main`
