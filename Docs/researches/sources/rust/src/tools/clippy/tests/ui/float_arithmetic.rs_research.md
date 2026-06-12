# Research: sources/rust/src/tools/clippy/tests/ui/float_arithmetic.rs

## Purpose
This Clippy UI test fixture targets arithmetic side effects, floating-point arithmetic operations, shadow reuse. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `float_arith_ref`, `float_foo`, `float_bar`, `float_baz`, `float_qux`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `float_arith_ref`, `float_foo`, `float_bar`, `float_baz`, `float_qux` isolate individual trigger shapes.

## Dependencies
None visible in the fixture. Lints explicitly involved include `arithmetic_side_effects`, `float_arithmetic`, `shadow_reuse`, `shadow_unrelated`, `no_effect`, `unnecessary_operation`, `op_ref`.

## Integration Points
Lint configuration is declared through `warn(clippy::arithmetic_side_effects, clippy::float_arithmetic)`, `allow(unused,
    clippy::shadow_reuse,
    clippy::shadow_unrelated,
    clippy::no_effect,
    clippy::unnecessary_operation,
    clippy::op_ref)`. Expected diagnostics are embedded with compiletest `//~` annotations (17 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
The strongest build signal is the presence of 17 expected diagnostic marker lines.

## Source Notes
The fixture has 82 source lines and 1293 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
