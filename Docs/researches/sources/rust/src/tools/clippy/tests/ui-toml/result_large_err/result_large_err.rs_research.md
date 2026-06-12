# Research: sources/rust/src/tools/clippy/tests/ui-toml/result_large_err/result_large_err.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `result large err` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`f\`, \`f2\`, \`f3\`, \`f4\`, \`main\``
- `structs: \`IgnoredError\``
- `enums: \`IgnoredErrorEnum\``
- `crate/item attributes include \`warn(clippy::result_large_err)\`, \`allow(clippy::large_enum_variant)\``
- `macro invocations include \`todo\``
- `lint/config focus inferred as \`clippy::result_large_err\`, \`clippy::large_enum_variant\`, \`result_large_err\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `compile-flags : --crate-name result_large_err`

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
- `Compiletest directives must still be honored: \`compile-flags\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/result_large_err/result_large_err.rs`
- `extension: .rs`
- `line_count: 30`
- `byte_count: 530`
- `functions: f, f2, f3, f4, main`
- `structs: IgnoredError`
- `enums: IgnoredErrorEnum`
