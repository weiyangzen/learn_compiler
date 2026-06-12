# Research: sources/rust/src/tools/clippy/tests/ui/empty_loop.rs

## Purpose
This Clippy UI test fixture targets empty infinite loops, never loop. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `should_trigger`, `should_not_trigger`, `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `should_trigger`, `should_not_trigger` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`proc_macros`, `use proc_macros::{external, inline_macros}`, `standard library APIs`. Lints explicitly involved include `empty_loop`, `never_loop`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macros.rs`. Lint configuration is declared through `warn(clippy::empty_loop)`, `allow(clippy::never_loop)`, `allow(clippy::empty_loop)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 54 source lines and 996 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
