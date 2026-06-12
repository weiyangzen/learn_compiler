# Research: sources/rust/src/tools/clippy/tests/ui/eq_op_macros.rs

## Purpose
This Clippy UI test fixture targets equal operands in comparisons or arithmetic, useless vec. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. macros: `assert_in_macro_def`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros.

## Dependencies
None visible in the fixture. Lints explicitly involved include `eq_op`, `useless_vec`.

## Integration Points
Lint configuration is declared through `warn(clippy::eq_op)`, `allow(clippy::useless_vec)`. Expected diagnostics are embedded with compiletest `//~` annotations (12 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 12 expected diagnostic marker lines.

## Source Notes
The fixture has 77 source lines and 1550 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
