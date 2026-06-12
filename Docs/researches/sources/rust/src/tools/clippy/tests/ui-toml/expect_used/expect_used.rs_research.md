# Research: sources/rust/src/tools/clippy/tests/ui-toml/expect_used/expect_used.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `expect used` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`expect_option\`, \`expect_result\`, \`main\`, \`test_expect_option\`, \`test_expect_result\`, \`test_fn\`, \`util\``
- `consts/statics: \`SOME\`, \`UNWRAPPED\``
- `crate/item attributes include \`warn(clippy::expect_used)\`, \`allow(clippy::unnecessary_literal_unwrap)\`, \`test\`, \`test\`, \`cfg(test)\`, \`cfg(test)\`, \`test\``
- `lint/config focus inferred as \`clippy::expect_used\`, \`clippy::unnecessary_literal_unwrap\`, \`expect_used\``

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/expect_used/expect_used.rs`
- `extension: .rs`
- `line_count: 54`
- `byte_count: 1048`
- `functions: expect_option, expect_result, main, test_expect_option, test_expect_result, test_fn, util`
- `consts/statics: SOME, UNWRAPPED`
- `first_comment: should not lint in \`#[cfg(test)]\` modules`
