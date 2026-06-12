# Research: sources/rust/src/tools/clippy/tests/ui/attrs.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `attrs` scenario.

## Important APIs/Data Structures
- `functions: \`test_attr_lint\`, \`false_positive_expr\`, \`false_positive_stmt\`, \`empty_and_false_positive_stmt\`, \`main\``
- `consts/statics: \`SOME_CONST\`, \`ANOTHER_CONST\`, \`YET_ANOTHER_CONST\`, \`GONNA_DEPRECATE_THIS_LATER\``
- `crate/item attributes include \`warn(clippy::inline_always, clippy::deprecated_semver)\`, \`allow(clippy::assertions_on_constants)\`, \`allow(clippy::missing_docs_in_private_items, clippy::panic, clippy::unreachable)\`, \`inline(always)\`, \`inline(always)\`, \`inline(always)\`, \`inline(always)\`, \`deprecated(since = "forever")\``
- `macro invocations include \`assert\`, \`unreachable\``
- `lint/config focus inferred as \`clippy::inline_always\`, \`clippy::deprecated_semver\`, \`clippy::assertions_on_constants\`, \`clippy::missing_docs_in_private_items\`, \`clippy::panic\`, \`clippy::unreachable\`, \`attrs\``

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
- `path: sources/rust/src/tools/clippy/tests/ui/attrs.rs`
- `extension: .rs`
- `line_count: 40`
- `byte_count: 812`
- `functions: test_attr_lint, false_positive_expr, false_positive_stmt, empty_and_false_positive_stmt, main`
- `consts/statics: SOME_CONST, ANOTHER_CONST, YET_ANOTHER_CONST, GONNA_DEPRECATE_THIS_LATER`
