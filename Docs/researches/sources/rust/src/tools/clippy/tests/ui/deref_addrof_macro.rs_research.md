# Research: sources/rust/src/tools/clippy/tests/ui/deref_addrof_macro.rs

## Purpose
This Clippy UI test fixture targets immediate dereference-of-address patterns. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `f`, `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `f` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros.

## Dependencies
`proc_macros`. Lints explicitly involved include `deref_addrof`.

## Integration Points
Compiletest directives: `//@ check-pass`, `//@aux-build:proc_macros.rs`. Lint configuration is declared through `warn(clippy::deref_addrof)`. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
`//@ check-pass` means the fixture must compile cleanly while still exercising non-diagnostic paths. Auxiliary build directives bring helper crates into the UI test environment.

## Source Notes
The fixture has 14 source lines and 205 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
