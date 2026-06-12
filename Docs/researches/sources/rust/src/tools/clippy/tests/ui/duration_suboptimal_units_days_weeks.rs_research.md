# Research: sources/rust/src/tools/clippy/tests/ui/duration_suboptimal_units_days_weeks.rs

## Purpose
This Clippy UI test fixture targets duration suboptimal units, duration constructors using suboptimal unit conversions. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
`feature(duration_constructors)`, `use std::time::Duration`. Lints explicitly involved include `duration_suboptimal_units`, `duration_suboptimal`.

## Integration Points
Lint configuration is declared through `warn(clippy::duration_suboptimal_units)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 17 source lines and 513 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
