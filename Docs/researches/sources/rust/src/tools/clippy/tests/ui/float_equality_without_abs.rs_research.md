# Research: sources/rust/src/tools/clippy/tests/ui/float_equality_without_abs.rs

## Purpose
This Clippy UI test fixture targets float equality checks that omit absolute-difference handling. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `is_roughly_equal`, `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `is_roughly_equal` isolate individual trigger shapes.

## Dependencies
`feature(f128)`, `feature(f16)`. Lints explicitly involved include `float_equality_without_abs`.

## Integration Points
Compiletest directives: `//@no-rustfix: suggestions cause type ambiguity`. Lint configuration is declared through `warn(clippy::float_equality_without_abs)`. Expected diagnostics are embedded with compiletest `//~` annotations (13 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes. Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
`//@no-rustfix` disables automatic fix verification for cases requiring multiple passes or intentionally unstable suggestions. The strongest build signal is the presence of 13 expected diagnostic marker lines.

## Source Notes
The fixture has 63 source lines and 1750 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
