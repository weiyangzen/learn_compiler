# Research: sources/rust/src/tools/clippy/tests/ui/explicit_write_in_test.rs

## Purpose
This Clippy UI test fixture targets direct `write!` macro calls where a simpler print/log macro is expected. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `test`.

## Control Flow
Helper/test functions such as `test` isolate individual trigger shapes.

## Dependencies
`use std::io::Write`. Lints explicitly involved include `explicit_write`.

## Integration Points
Compiletest directives: `//@ check-pass`. Lint configuration is declared through `warn(clippy::explicit_write)`. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
`//@ check-pass` means the fixture must compile cleanly while still exercising non-diagnostic paths.

## Source Notes
The fixture has 9 source lines and 210 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
