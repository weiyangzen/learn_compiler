# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/non-exhaustive-enum.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `non exhaustive enum` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `enums: \`ErrorKind\`, \`ExtNonExhaustiveEnum\`, \`ExtNonExhaustiveVariant\``
- `crate/item attributes include \`non_exhaustive\`, \`doc(hidden)\`, \`non_exhaustive\`, \`non_exhaustive\`, \`non_exhaustive\`, \`non_exhaustive\`, \`non_exhaustive\``
- `lint/config focus inferred as \`non_exhaustive_enum\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`

## Dependencies
- `Rust standard library and Clippy UI test harness`

## Integration Points
- `Integrated through Clippy compiletest as a UI fixture with diagnostics checked against adjacent expected-output files.`
- `Path and filename select the fixture family; sibling \`clippy.toml\` files can change lint configuration for this source.`
- `Referenced from primary tests through \`aux-build\` or crate imports, so its API surface must stay compatible with those call sites.`

## Risks
- `Small syntactic edits can move spans and require expected stderr/fixed output updates.`
- `Changing attributes, feature gates, or edition directives may turn a lint fixture into a parse/type-check failure instead of the intended Clippy diagnostic.`

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/non-exhaustive-enum.rs`
- `extension: .rs`
- `line_count: 29`
- `byte_count: 509`
- `enums: ErrorKind, ExtNonExhaustiveEnum, ExtNonExhaustiveVariant`
- `first_comment: Stripped down version of the ErrorKind enum of std`
