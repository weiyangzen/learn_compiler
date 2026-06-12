# Research: sources/rust/src/tools/clippy/tests/ui/almost_complete_range.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `almost complete range` scenario. Harness directives such as `edition` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\`, \`_under_msrv\`, \`_meets_msrv\``
- `crate/item attributes include \`feature(stmt_expr_attributes)\`, \`warn(clippy::almost_complete_range)\`, \`allow(ellipsis_inclusive_range_patterns)\`, \`allow(clippy::needless_parens_on_range_literals)\`, \`allow(clippy::double_parens)\`, \`inline_macros\`, \`rustfmt::skip\`, \`clippy::msrv = "1.25"\``
- `macro invocations include \`inline\`, \`external\``
- `lint/config focus inferred as \`clippy::almost_complete_range\`, \`clippy::needless_parens_on_range_literals\`, \`clippy::double_parens\`, \`clippy::msrv\`, \`almost_complete_range\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `extern crate proc_macros`
- `use proc_macros::{external, inline_macros}`
- `edition :2018`
- `aux-build :proc_macros.rs`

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
- `Compiletest directives must still be honored: \`edition\`, \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/almost_complete_range.rs`
- `extension: .rs`
- `line_count: 118`
- `byte_count: 2724`
- `functions: main, _under_msrv, _meets_msrv`
