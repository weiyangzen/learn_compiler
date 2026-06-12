# Research: sources/rust/src/tools/clippy/tests/ui/disallowed_names.rs

## Purpose
This Clippy UI test fixture targets needless ifs, similar names, single match. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `test`, `main`, `issue_1647`, `issue_1647_ref`, `issue_1647_ref_mut`, `issue_14958_proc_macro`, `issue_7305`, `nested`, `test_with_disallowed_name`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `test`, `issue_1647`, `issue_1647_ref`, `issue_1647_ref_mut`, `issue_14958_proc_macro`, `issue_7305`, `nested`, `test_with_disallowed_name` isolate individual trigger shapes. Modules `tests` group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`proc_macros`, `use proc_macros::{external, with_span}`. Lints explicitly involved include `needless_ifs`, `similar_names`, `single_match`, `toplevel_ref_arg`, `disallowed_names`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macros.rs`. Lint configuration is declared through `allow(dead_code,
    clippy::needless_ifs,
    clippy::similar_names,
    clippy::single_match,
    clippy::toplevel_ref_arg,
    unused_mut,
    unused_variables)`, `warn(clippy::disallowed_names)`. Expected diagnostics are embedded with compiletest `//~` annotations (14 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 14 expected diagnostic marker lines.

## Source Notes
The fixture has 100 source lines and 2016 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
