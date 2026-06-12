# Research: sources/rust/src/tools/clippy/tests/ui/drain_collect_nostd.rs

## Purpose
This Clippy UI test fixture targets collecting a full `drain` instead of moving/taking the collection. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `remove_all`.

## Control Flow
Helper/test functions such as `remove_all` isolate individual trigger shapes.

## Dependencies
`alloc`, `no_std`, `use alloc::vec::Vec`. Lints explicitly involved include `drain_collect`.

## Integration Points
Lint configuration is declared through `warn(clippy::drain_collect)`. Expected diagnostics are embedded with compiletest `//~` annotations (1 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The no-std setup means suggestions must avoid requiring `std`-only APIs.

## Test/Build Signals
The strongest build signal is the presence of 1 expected diagnostic marker lines.

## Source Notes
The fixture has 9 source lines and 182 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
