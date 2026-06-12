# Research: sources/rust/src/tools/clippy/tests/ui-toml/lint_decimal_readability/test.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `lint decimal readability` scenario.

## Important APIs/Data Structures
- `functions: \`allow_inconsistent_digit_grouping\`, \`main\``
- `crate/item attributes include \`allow(clippy::excessive_precision)\`, \`warn(clippy::unreadable_literal)\`, \`allow(clippy::inconsistent_digit_grouping)\``
- `lint/config focus inferred as \`clippy::excessive_precision\`, \`clippy::unreadable_literal\`, \`clippy::inconsistent_digit_grouping\`, \`clippy::inconsistent\`, \`lint_decimal_readability\``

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

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/lint_decimal_readability/test.rs`
- `extension: .rs`
- `line_count: 23`
- `byte_count: 613`
- `functions: allow_inconsistent_digit_grouping, main`
- `first_comment: due to clippy::inconsistent-digit-grouping`
