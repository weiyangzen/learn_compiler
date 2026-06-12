# Research: sources/rust/src/tools/clippy/tests/ui/floating_point_arithmetic_nostd.rs

## Purpose
This Clippy UI test fixture targets imprecise flops, floating-point expressions with more precise/efficient methods. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `mul_add`, `fake_abs1`, `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `mul_add`, `fake_abs1` isolate individual trigger shapes. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`no_std`. Lints explicitly involved include `imprecise_flops`, `suboptimal_flops`.

## Integration Points
Compiletest directives: `//@ check-pass`. Lint configuration is declared through `warn(clippy::imprecise_flops)`, `warn(clippy::suboptimal_flops)`. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The no-std setup means suggestions must avoid requiring `std`-only APIs. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
`//@ check-pass` means the fixture must compile cleanly while still exercising non-diagnostic paths.

## Source Notes
The fixture has 24 source lines and 543 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
