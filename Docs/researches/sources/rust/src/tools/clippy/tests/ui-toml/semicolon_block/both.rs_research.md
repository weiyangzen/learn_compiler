# Research: sources/rust/src/tools/clippy/tests/ui-toml/semicolon_block/both.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `both` scenario.

## Important APIs/Data Structures
- `functions: \`unit_fn_block\`, \`main\``
- `macros: \`m\``
- `crate/item attributes include \`allow(
    unused,
    clippy::unused_unit,
    clippy::unnecessary_operation,\`, \`warn(clippy::semicolon_inside_block)\`, \`warn(clippy::semicolon_outside_block)\`, \`rustfmt::skip\``
- `macro invocations include \`m\``
- `lint/config focus inferred as \`clippy::unused_unit\`, \`clippy::unnecessary_operation\`, \`clippy::no_effect\`, \`clippy::single_element_loop\`, \`clippy::semicolon_inside_block\`, \`clippy::semicolon_outside_block\`, \`both\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Unsafe or assembly syntax is part of the fixture, requiring target/feature gating to keep diagnostics deterministic.`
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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/semicolon_block/both.rs`
- `extension: .rs`
- `line_count: 89`
- `byte_count: 1357`
- `functions: unit_fn_block, main`
- `macros: m`
