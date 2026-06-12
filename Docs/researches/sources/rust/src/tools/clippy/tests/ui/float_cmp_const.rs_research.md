# Research: sources/rust/src/tools/clippy/tests/ui/float_cmp_const.rs

## Purpose
This Clippy UI test fixture targets float cmp const, direct floating-point equality comparisons, no effect. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `eq_one`, `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `eq_one` isolate individual trigger shapes. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
None visible in the fixture. Lints explicitly involved include `float_cmp_const`, `float_cmp`, `no_effect`, `unnecessary_operation`.

## Integration Points
Compiletest directives: `//@no-rustfix: suggestions have an error margin placeholder`. Lint configuration is declared through `warn(clippy::float_cmp_const)`, `allow(clippy::float_cmp)`, `allow(unused, clippy::no_effect, clippy::unnecessary_operation)`. Expected diagnostics are embedded with compiletest `//~` annotations (8 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
`//@no-rustfix` disables automatic fix verification for cases requiring multiple passes or intentionally unstable suggestions. The strongest build signal is the presence of 8 expected diagnostic marker lines.

## Source Notes
The fixture has 70 source lines and 1666 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
