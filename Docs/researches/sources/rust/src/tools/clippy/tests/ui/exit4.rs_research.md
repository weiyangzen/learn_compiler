# Research: sources/rust/src/tools/clippy/tests/ui/exit4.rs

## Purpose
This Clippy UI test fixture targets process exits from application code. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
`standard library APIs`. Lints explicitly involved include `exit`.

## Integration Points
Compiletest directives: `//@ check-pass`, `//@compile-flags: --test`. Lint configuration is declared through `warn(clippy::exit)`. It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Process-exit lint behavior depends on crate/test type and command-line lint levels, so companion compile-flag tests must stay aligned.

## Test/Build Signals
`//@ check-pass` means the fixture must compile cleanly while still exercising non-diagnostic paths.

## Source Notes
The fixture has 8 source lines and 105 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
