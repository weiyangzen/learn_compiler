# Research: sources/rust/src/tools/clippy/tests/ui/floating_point_logbase.rs

## Purpose
This Clippy UI test fixture targets floating-point expressions with more precise/efficient methods, unnecessary cast. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
None visible in the fixture. Lints explicitly involved include `suboptimal_flops`, `unnecessary_cast`.

## Integration Points
Lint configuration is declared through `warn(clippy::suboptimal_flops)`, `allow(clippy::unnecessary_cast)`. Expected diagnostics are embedded with compiletest `//~` annotations (5 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
The strongest build signal is the presence of 5 expected diagnostic marker lines.

## Source Notes
The fixture has 22 source lines and 621 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
