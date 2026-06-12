# Research: sources/rust/src/tools/clippy/tests/ui/floating_point_abs.rs

## Purpose
This Clippy UI test fixture targets floating-point expressions with more precise/efficient methods. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `in_const_context`, `fake_abs1`, `fake_abs2`, `fake_abs3`, `fake_abs4`, `fake_abs5`, `fake_nabs1`, `fake_nabs2`, `fake_nabs3`, `not_fake_abs1`, and 5 more. structs: `A`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `in_const_context`, `fake_abs1`, `fake_abs2`, `fake_abs3`, `fake_abs4`, `fake_abs5`, `fake_nabs1`, `fake_nabs2`, and 6 more isolate individual trigger shapes. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
None visible in the fixture. Lints explicitly involved include `suboptimal_flops`.

## Integration Points
Lint configuration is declared through `warn(clippy::suboptimal_flops)`. Expected diagnostics are embedded with compiletest `//~` annotations (8 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
The strongest build signal is the presence of 8 expected diagnostic marker lines.

## Source Notes
The fixture has 76 source lines and 1477 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
