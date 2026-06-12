# Research: sources/rust/src/tools/clippy/tests/ui-toml/suppress_lint_in_const/test.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `suppress lint in const` scenario.

## Important APIs/Data Structures
- `functions: \`idx\`, \`idx4\`, \`main\`, \`is_negative\``
- `structs: \`Integer\``
- `impl blocks: \`Integer<'a>\``
- `consts/statics: \`ARR\`, \`REF\`, \`fn\`, \`fn\`, \`N\`, \`M\`, \`fn\``
- `crate/item attributes include \`warn(clippy::indexing_slicing)\`, \`warn(clippy::out_of_bounds_indexing)\`, \`allow(
    unconditional_panic,
    clippy::no_effect,
    clippy::unnecessary_o\``
- `macro invocations include \`vec\``
- `lint/config focus inferred as \`clippy::indexing_slicing\`, \`clippy::out_of_bounds_indexing\`, \`clippy::no_effect\`, \`clippy::unnecessary_operation\`, \`clippy::useless_vec\`, \`clippy::needless_lifetimes\`, \`suppress_lint_in_const\``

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
- `Macro expansion can hide or shift spans; macro helper changes should be checked against all tests importing this file.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/suppress_lint_in_const/test.rs`
- `extension: .rs`
- `line_count: 70`
- `byte_count: 2139`
- `functions: idx, idx4, main, is_negative`
- `structs: Integer`
- `impl blocks: Integer<'a>`
- `consts/statics: ARR, REF, fn, fn, N, M, fn`
- `first_comment: We also check the out_of_bounds_indexing lint here, because it lints similar things and`
