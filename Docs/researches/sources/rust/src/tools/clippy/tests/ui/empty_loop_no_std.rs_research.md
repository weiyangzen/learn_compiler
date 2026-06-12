# Research: sources/rust/src/tools/clippy/tests/ui/empty_loop_no_std.rs

## Purpose
This Clippy UI test fixture targets empty infinite loops. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`no_std`. Lints explicitly involved include `empty_loop`.

## Integration Points
Compiletest directives: `//@compile-flags: -Clink-arg=-nostartfiles`. Lint configuration is declared through `warn(clippy::empty_loop)`. Expected diagnostics are embedded with compiletest `//~` annotations (1 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The no-std setup means suggestions must avoid requiring `std`-only APIs.

## Test/Build Signals
The strongest build signal is the presence of 1 expected diagnostic marker lines.

## Source Notes
The fixture has 10 source lines and 237 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
