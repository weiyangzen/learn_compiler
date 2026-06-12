# Research: sources/rust/tests/ui/moves/assignment-of-clone-call-on-ref-due-to-missing-bound.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `assignment-of-clone-call-on-ref-due-to-missing-bound`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function do_stuff`, `function fail`, `function main`, `struct Class`, `enum Day`, `impl Class`.
- Attributes visible in the source include `#![allow(unused_variables, dead_code)]`, `#[derive(Debug, Eq, PartialEq, Hash)]`.
- Imported APIs/crates include `std::collections::{BTreeMap, HashSet}`.
- Notable language/library signals include printing.
- Size signal: 31 total line(s), 26 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, question-mark propagation.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::collections::{BTreeMap, HashSet}`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Custom compiler flags make the test sensitive to phase ordering and option-specific behavior.

## Test/Build Signals
- Harness directives present: `run-rustfix`; `revisions: current next`; `[next] compile-flags: -Znext-solver`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
