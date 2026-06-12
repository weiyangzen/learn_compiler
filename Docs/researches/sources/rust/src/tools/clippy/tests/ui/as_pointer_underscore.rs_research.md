# Research: sources/rust/src/tools/clippy/tests/ui/as_pointer_underscore.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `as pointer underscore` scenario.

## Important APIs/Data Structures
- `functions: \`f\`, \`g\``
- `structs: \`S\``
- `crate/item attributes include \`warn(clippy::as_pointer_underscore)\`, \`crate_type = "lib"\`, \`no_std\``
- `lint/config focus inferred as \`clippy::as_pointer_underscore\`, \`as_pointer_underscore\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/as_pointer_underscore.rs`
- `extension: .rs`
- `line_count: 15`
- `byte_count: 256`
- `functions: f, g`
- `structs: S`
