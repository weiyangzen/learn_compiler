# Research: sources/rust/src/tools/clippy/tests/ui/as_underscore_unfixable.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `as underscore unfixable` scenario. Harness directives such as `no-rustfix` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `crate/item attributes include \`warn(clippy::as_underscore)\``
- `lint/config focus inferred as \`clippy::as_underscore\`, \`as_underscore_unfixable\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`
- `Async constructs are present, so the lint path includes future generation or await analysis.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`
- `The filename/revision suggests negative or unfixable coverage; making it lint-clean may remove the regression case.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`
- `Compiletest directives must still be honored: \`no-rustfix\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/as_underscore_unfixable.rs`
- `extension: .rs`
- `line_count: 14`
- `byte_count: 293`
- `functions: main`
- `first_comment: From issue #15282`
