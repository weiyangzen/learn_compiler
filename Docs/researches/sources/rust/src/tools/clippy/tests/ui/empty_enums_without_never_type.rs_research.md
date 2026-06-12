# Research: sources/rust/src/tools/clippy/tests/ui/empty_enums_without_never_type.rs

## Purpose
This Clippy UI test fixture targets empty enums. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. enums: `Empty`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
None visible in the fixture. Lints explicitly involved include `empty_enums`.

## Integration Points
Compiletest directives: `//@ check-pass`. Lint configuration is declared through `warn(clippy::empty_enums)`. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
`//@ check-pass` means the fixture must compile cleanly while still exercising non-diagnostic paths.

## Source Notes
The fixture has 8 source lines and 136 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
