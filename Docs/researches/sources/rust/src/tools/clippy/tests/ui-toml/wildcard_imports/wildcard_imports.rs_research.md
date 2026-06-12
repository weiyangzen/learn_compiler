# Research: sources/rust/src/tools/clippy/tests/ui-toml/wildcard_imports/wildcard_imports.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `wildcard imports` scenario. Harness directives such as `aux-build` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`print\`, \`my_util_fn\`, \`main\``
- `consts/statics: \`FOO\`, \`BAR\`, \`SOME_CONST\`, \`SOME_STATIC\``
- `crate/item attributes include \`warn(clippy::wildcard_imports)\``
- `macro invocations include \`proc_macros::external\``
- `lint/config focus inferred as \`clippy::wildcard_imports\`, \`wildcard_imports\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `use my_crate::utils::*`
- `use prelude::*`
- `use my_crate::utils2::*`
- `aux-build :../../ui/auxiliary/proc_macros.rs`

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
- `Compiletest directives must still be honored: \`aux-build\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/wildcard_imports/wildcard_imports.rs`
- `extension: .rs`
- `line_count: 41`
- `byte_count: 682`
- `functions: print, my_util_fn, main`
- `consts/statics: FOO, BAR, SOME_CONST, SOME_STATIC`
