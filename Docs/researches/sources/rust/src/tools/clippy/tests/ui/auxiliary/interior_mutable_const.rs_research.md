# Research: sources/rust/src/tools/clippy/tests/ui/auxiliary/interior_mutable_const.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `interior mutable const` scenario. It is an auxiliary crate or helper module compiled for another UI test rather than a standalone lint case.

## Important APIs/Data Structures
- `structs: \`Wrapper\``
- `enums: \`Private\``
- `consts/statics: \`WRAPPED_PRIVATE_UNFROZEN_VARIANT\`, \`WRAPPED_PRIVATE_FROZEN_VARIANT\``
- `crate/item attributes include \`allow(clippy::declare_interior_mutable_const)\``
- `lint/config focus inferred as \`clippy::declare_interior_mutable_const\`, \`interior_mutable_const\``

## Control Flow
- `Control flow is mostly declarative: items, attributes, macros, or constants are compiled so Clippy can inspect the HIR/MIR shape.`

## Dependencies
- `use std::sync::atomic::AtomicUsize`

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
- `path: sources/rust/src/tools/clippy/tests/ui/auxiliary/interior_mutable_const.rs`
- `extension: .rs`
- `line_count: 16`
- `byte_count: 547`
- `structs: Wrapper`
- `enums: Private`
- `consts/statics: WRAPPED_PRIVATE_UNFROZEN_VARIANT, WRAPPED_PRIVATE_FROZEN_VARIANT`
- `first_comment: this file solely exists to test constants defined in foreign crates.`
