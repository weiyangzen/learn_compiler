# Research: sources/rust/src/tools/clippy/tests/ui-toml/panic/panic.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `panic` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\`, \`issue_13292\`, \`lonely_test\`, \`test_fn\`, \`bar\``
- `enums: \`Enam\`, \`Enam\`, \`Enam\`, \`Enam\``
- `crate/item attributes include \`warn(clippy::panic)\`, \`test\`, \`cfg(test)\`, \`cfg(test)\`, \`test\``
- `macro invocations include \`panic\``
- `lint/config focus inferred as \`clippy::panic\`, \`panic\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Branching/loop syntax is deliberately present to give Clippy concrete control-flow shapes to lint.`

## Dependencies
- `use std::panic::panic_any`
- `compile-flags : --test`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/panic/panic.rs`
- `extension: .rs`
- `line_count: 61`
- `byte_count: 910`
- `functions: main, issue_13292, lonely_test, test_fn, bar`
- `enums: Enam, Enam, Enam, Enam`
- `first_comment: should not lint in \`#[cfg(test)]\` modules`
