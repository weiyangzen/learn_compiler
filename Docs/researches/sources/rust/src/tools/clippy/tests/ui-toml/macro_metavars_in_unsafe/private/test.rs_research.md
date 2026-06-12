# Research: sources/rust/src/tools/clippy/tests/ui-toml/macro_metavars_in_unsafe/private/test.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `macro metavars in unsafe` scenario.

## Important APIs/Data Structures
- `functions: \`main\``
- `macros: \`mac\``
- `crate/item attributes include \`warn(clippy::macro_metavars_in_unsafe)\``
- `macro invocations include \`dbg\`, \`mac\``
- `lint/config focus inferred as \`clippy::macro_metavars_in_unsafe\`, \`macro_metavars_in_unsafe\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Unsafe or assembly syntax is part of the fixture, requiring target/feature gating to keep diagnostics deterministic.`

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
- `path: sources/rust/src/tools/clippy/tests/ui-toml/macro_metavars_in_unsafe/private/test.rs`
- `extension: .rs`
- `line_count: 15`
- `byte_count: 314`
- `functions: main`
- `macros: mac`
- `first_comment: ! Tests macro_metavars_in_unsafe with private (non-exported) macros`
