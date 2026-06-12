# Research: sources/rust/src/tools/clippy/tests/ui/float_cmp.rs

## Purpose
This Clippy UI test fixture targets direct floating-point equality comparisons, no effect, op ref. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `twice`, `eq_fl`, `fl_eq`, `eq`, `main`. structs: `X`. impls: `PartialEq for X`, `PartialEq<f32> for X`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `twice`, `eq_fl`, `fl_eq` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`use std::ops::Add`. Lints explicitly involved include `float_cmp`, `no_effect`, `op_ref`, `unnecessary_operation`, `cast_lossless`.

## Integration Points
Compiletest directives: `//@no-rustfix: suggestions have an error margin placeholder`. Lint configuration is declared through `warn(clippy::float_cmp)`, `allow(unused,
    clippy::no_effect,
    clippy::op_ref,
    clippy::unnecessary_operation,
    clippy::cast_lossless)`. Expected diagnostics are embedded with compiletest `//~` annotations (6 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
`//@no-rustfix` disables automatic fix verification for cases requiring multiple passes or intentionally unstable suggestions. The strongest build signal is the presence of 6 expected diagnostic marker lines.

## Source Notes
The fixture has 139 source lines and 3357 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
