# Research: sources/rust/src/tools/clippy/tests/ui/blanket_clippy_restriction_lints.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `blanket clippy restriction lints` scenario. Harness directives such as `compile-flags` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`main\``
- `crate/item attributes include \`warn(clippy::blanket_clippy_restriction_lints)\`, \`warn(clippy::restriction)\`, \`deny(clippy::restriction)\`, \`forbid(clippy::restriction)\``
- `lint/config focus inferred as \`clippy::restriction\`, \`clippy::blanket_clippy_restriction_lints\`, \`blanket_clippy_restriction_lints\``

## Control Flow
- `Execution starts at \`main\`, but the fixture is primarily compiled for diagnostics rather than runtime behavior.`

## Dependencies
- `compile-flags : -W clippy::restriction`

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
- `path: sources/rust/src/tools/clippy/tests/ui/blanket_clippy_restriction_lints.rs`
- `extension: .rs`
- `line_count: 14`
- `byte_count: 408`
- `functions: main`
- `first_comment: ! Test that the whole restriction group is not enabled.`
