# Research: sources/rust/src/tools/clippy/tests/ui/eprint_with_newline.rs

## Purpose
This Clippy UI test fixture targets print literal, print with newline, `eprint!` calls ending in a newline. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. macros: `newline`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros.

## Dependencies
None visible in the fixture. Lints explicitly involved include `print_literal`, `print_with_newline`, `eprint_with_newline`.

## Integration Points
Lint configuration is declared through `allow(clippy::print_literal)`, `warn(clippy::print_with_newline)`. Expected diagnostics are embedded with compiletest `//~` annotations (9 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 9 expected diagnostic marker lines.

## Source Notes
The fixture has 76 source lines and 1473 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
