# Research: sources/rust/src/tools/clippy/tests/ui/excessive_precision.rs

## Purpose
This Clippy UI test fixture targets floating-point literals with excessive precision, print literal, useless vec. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. structs: `ExcessivelyPreciseStruct`. traits: `ExcessivelyPreciseTrait`. impls: `ExcessivelyPreciseStruct`. macros: `make_pi`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
None visible in the fixture. Lints explicitly involved include `excessive_precision`, `print_literal`, `useless_vec`, `approx_constant`.

## Integration Points
Lint configuration is declared through `warn(clippy::excessive_precision)`, `allow(dead_code,
    overflowing_literals,
    unused_variables,
    clippy::print_literal,
    clippy::useless_vec,
    clippy::approx_constant)`. Expected diagnostics are embedded with compiletest `//~` annotations (19 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
The strongest build signal is the presence of 19 expected diagnostic marker lines.

## Source Notes
The fixture has 147 source lines and 4509 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
