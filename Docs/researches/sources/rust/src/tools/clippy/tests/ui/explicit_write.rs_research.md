# Research: sources/rust/src/tools/clippy/tests/ui/explicit_write.rs

## Purpose
This Clippy UI test fixture targets direct `write!` macro calls where a simpler print/log macro is expected. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `stdout`, `stderr`, `main`. macros: `one`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `stdout`, `stderr` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros.

## Dependencies
`use std::io::Write`, `use std::fmt::Write`. Lints explicitly involved include `explicit_write`.

## Integration Points
Lint configuration is declared through `warn(clippy::explicit_write)`. Expected diagnostics are embedded with compiletest `//~` annotations (13 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 13 expected diagnostic marker lines.

## Source Notes
The fixture has 77 source lines and 2437 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
