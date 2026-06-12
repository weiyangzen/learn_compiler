# Research: sources/rust/src/tools/clippy/tests/ui/empty_enums.rs

## Purpose
This Clippy UI test fixture targets empty enums. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. enums: `Empty`, `NotReallyEmpty`, `OneVisibleVariant`, `CfgInsideVariant`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Modules `issue15910` group related examples and keep similarly named items from colliding.

## Dependencies
`feature(never_type)`. Lints explicitly involved include `empty_enums`.

## Integration Points
Lint configuration is declared through `warn(clippy::empty_enums)`. Expected diagnostics are embedded with compiletest `//~` annotations (1 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 1 expected diagnostic marker lines.

## Source Notes
The fixture has 25 source lines and 400 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
