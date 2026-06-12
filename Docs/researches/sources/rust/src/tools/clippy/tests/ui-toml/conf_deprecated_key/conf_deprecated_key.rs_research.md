# Research: sources/rust/src/tools/clippy/tests/ui-toml/conf_deprecated_key/conf_deprecated_key.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `conf deprecated key` scenario.

## Important APIs/Data Structures
- `functions: \`main\`, \`cognitive_complexity\``
- `crate/item attributes include \`warn(clippy::cognitive_complexity)\``
- `macro invocations include \`vec\`, \`println\``
- `lint/config focus inferred as \`clippy::cognitive_complexity\`, \`conf_deprecated_key\``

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/conf_deprecated_key/conf_deprecated_key.rs`
- `extension: .rs`
- `line_count: 12`
- `byte_count: 221`
- `functions: main, cognitive_complexity`
