# Research: sources/rust/src/tools/clippy/tests/ui-toml/impl_trait_in_params/impl_trait_in_params.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `impl trait in params` scenario. Harness directives such as `no-rustfix` shape how compiletest invokes the file.

## Important APIs/Data Structures
- `functions: \`t\`, \`tt\`, \`t\`, \`tt\``
- `traits: \`Trait\`, \`Private\`, \`Public\``
- `crate/item attributes include \`warn(clippy::impl_trait_in_params)\`, \`no_main\``
- `lint/config focus inferred as \`clippy::impl_trait_in_params\`, \`impl_trait_in_params\``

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
- `Compiletest directives must still be honored: \`no-rustfix\`.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/impl_trait_in_params/impl_trait_in_params.rs`
- `extension: .rs`
- `line_count: 16`
- `byte_count: 355`
- `functions: t, tt, t, tt`
- `traits: Trait, Private, Public`
- `first_comment: ! As avoid-breaking-exported-api is \`false\`, nothing here should lint`
