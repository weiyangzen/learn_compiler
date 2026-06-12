# Research: sources/rust/src/tools/clippy/tests/ui-toml/excessive_precision/excessive_precision.rs

## Purpose
This Rust UI fixture exercises Clippy behavior for the `excessive precision` scenario.

## Important APIs/Data Structures
- `functions: \`main\``
- `structs: \`ExcessivelyPreciseStruct\``
- `traits: \`ExcessivelyPreciseTrait\``
- `impl blocks: \`ExcessivelyPreciseStruct\``
- `consts/statics: \`_\`, \`_\`, \`STATIC1\`, \`STATIC2\`, \`mut\`, \`mut\`, \`GOOD1\`, \`GOOD2\` and 2 more`
- `crate/item attributes include \`warn(clippy::excessive_precision)\`, \`allow(
    dead_code,
    overflowing_literals,
    unused_variables,
    clippy\``
- `lint/config focus inferred as \`clippy::excessive_precision\`, \`clippy::print_literal\`, \`clippy::useless_vec\`, \`excessive_precision\``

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

## Test/Build Signals
- `Primary build signal is the Clippy UI test harness for this file or fixture directory.`
- `Relevant expected \`.stderr\`/\`.fixed\` files, if present beside the source, should change only when diagnostics or suggestions intentionally change.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/excessive_precision/excessive_precision.rs`
- `extension: .rs`
- `line_count: 38`
- `byte_count: 1030`
- `functions: main`
- `structs: ExcessivelyPreciseStruct`
- `traits: ExcessivelyPreciseTrait`
- `impl blocks: ExcessivelyPreciseStruct`
- `consts/statics: _, _, STATIC1, STATIC2, mut, mut, GOOD1, GOOD2`
- `first_comment: Overly specified constants`
