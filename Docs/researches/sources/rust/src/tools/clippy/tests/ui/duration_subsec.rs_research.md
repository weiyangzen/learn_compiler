# Research: sources/rust/src/tools/clippy/tests/ui/duration_subsec.rs

## Purpose
This Clippy UI test fixture targets needless borrow, subsecond duration calculations expressible through API methods. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
`use std::time::Duration`. Lints explicitly involved include `needless_borrow`, `duration_subsec`.

## Integration Points
Lint configuration is declared through `allow(dead_code, clippy::needless_borrow)`, `warn(clippy::duration_subsec)`. Expected diagnostics are embedded with compiletest `//~` annotations (4 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 4 expected diagnostic marker lines.

## Source Notes
The fixture has 32 source lines and 878 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
