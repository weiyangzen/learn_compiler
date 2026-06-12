# Research: sources/rust/src/tools/clippy/tests/ui/duration_suboptimal_units.rs

## Purpose
This Clippy UI test fixture targets duration suboptimal units, msrv, duration constructors using suboptimal unit conversions. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `from_secs`, `test`, `issue16457`, `insufficient_msrv`, `sufficient_msrv`. structs: `Duration`. impls: `Duration`. macros: `mac`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `from_secs`, `test`, `issue16457`, `insufficient_msrv`, `sufficient_msrv` isolate individual trigger shapes. Modules `my_duration` group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`use std::time::Duration`. Lints explicitly involved include `duration_suboptimal_units`, `msrv`, `duration_suboptimal`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macros.rs`. Lint configuration is declared through `warn(clippy::duration_suboptimal_units)`. Expected diagnostics are embedded with compiletest `//~` annotations (13 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 13 expected diagnostic marker lines.

## Source Notes
The fixture has 107 source lines and 2991 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
