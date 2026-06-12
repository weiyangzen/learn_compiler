# Research: sources/rust/src/tools/clippy/tests/ui/double_must_use.rs

## Purpose
This Clippy UI test fixture targets duplicated `must_use` signals, result unit err. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `must_use_result`, `must_use_tuple`, `must_use_array`, `must_use_with_note`, `async_must_use`, `async_must_use_result`, `must_use_result_with_uninhabited`, `must_use_result_with_uninhabited_2`, `must_use_controlflow_with_uninhabited`, `must_use_controlflow_with_uninhabited_2`, and 1 more. structs: `T`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `must_use_result`, `must_use_tuple`, `must_use_array`, `must_use_with_note`, `async_must_use`, `async_must_use_result`, `must_use_result_with_uninhabited`, `must_use_result_with_uninhabited_2`, and 2 more isolate individual trigger shapes.

## Dependencies
`feature(never_type)`, `use std::ops::ControlFlow`. Lints explicitly involved include `double_must_use`, `result_unit_err`.

## Integration Points
Lint configuration is declared through `warn(clippy::double_must_use)`, `allow(clippy::result_unit_err)`. Expected diagnostics are embedded with compiletest `//~` annotations (6 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 6 expected diagnostic marker lines.

## Source Notes
The fixture has 71 source lines and 1312 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
