# Research: sources/rust/src/tools/clippy/tests/ui-toml/large_include_file/large_include_file.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `large include file` scenario.

## Important APIs/Data Structures
- `functions: \`main\``
- `consts/statics: \`GOOD_INCLUDE_BYTES\`, \`GOOD_INCLUDE_STR\`, \`ALLOWED_TOO_BIG_INCLUDE_BYTES\`, \`ALLOWED_TOO_BIG_INCLUDE_STR\`, \`TOO_BIG_INCLUDE_BYTES\`, \`TOO_BIG_INCLUDE_STR\``
- `crate/item attributes include \`warn(clippy::large_include_file)\`, \`allow(clippy::literal_string_with_formatting_args)\`, \`allow(clippy::large_include_file)\`, \`allow(clippy::large_include_file)\`, \`doc = include_str!("too_big.txt")\`, \`doc = include_str!("empty.txt")\``
- `macro invocations include \`include_bytes\`, \`include_str\``
- `lint/config focus inferred as \`clippy::large_include_file\`, \`clippy::literal_string_with_formatting_args\`, \`large_include_file\``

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/large_include_file/large_include_file.rs`
- `extension: .rs`
- `line_count: 24`
- `byte_count: 873`
- `functions: main`
- `consts/statics: GOOD_INCLUDE_BYTES, GOOD_INCLUDE_STR, ALLOWED_TOO_BIG_INCLUDE_BYTES, ALLOWED_TOO_BIG_INCLUDE_STR, TOO_BIG_INCLUDE_BYTES, TOO_BIG_INCLUDE_STR`
- `first_comment: Good`
