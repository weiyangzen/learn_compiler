# Research: sources/rust/src/tools/clippy/tests/ui/filter_map_next.rs

## Purpose
This Clippy UI test fixture targets `filter_map(...).next()` chains. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
None visible in the fixture. Lints explicitly involved include `filter_map_next`.

## Integration Points
Lint configuration is declared through `warn(clippy::filter_map_next)`. Expected diagnostics are embedded with compiletest `//~` annotations (1 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 1 expected diagnostic marker lines.

## Source Notes
The fixture has 20 source lines and 372 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
