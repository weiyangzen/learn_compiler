# Research: sources/rust/src/tools/clippy/tests/ui-toml/private-doc-errors/doc_lints.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `doc lints` scenario.

## Important APIs/Data Structures
- `functions: \`you_dont_see_me\`, \`only_crate_wide_accessible\`, \`private\`, \`f\`, \`test\`, \`main\``
- `structs: \`S\`, \`T\``
- `impl blocks: \`S\`, \`T\``
- `crate/item attributes include \`deny(
    clippy::unnecessary_safety_doc,
    clippy::missing_errors_doc,
    cl\`, \`doc(hidden)\`, \`warn(clippy::missing_errors_doc)\`, \`test\``
- `macro invocations include \`unimplemented\`, \`panic\``
- `lint/config focus inferred as \`clippy::unnecessary_safety_doc\`, \`clippy::missing_errors_doc\`, \`clippy::missing_panics_doc\`, \`doc_lints\``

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/private-doc-errors/doc_lints.rs`
- `extension: .rs`
- `line_count: 60`
- `byte_count: 1359`
- `functions: you_dont_see_me, only_crate_wide_accessible, private, f, test, main`
- `structs: S, T`
- `impl blocks: S, T`
- `first_comment: / This is a private function, skip to match behavior with \`missing_safety_doc\`.`
