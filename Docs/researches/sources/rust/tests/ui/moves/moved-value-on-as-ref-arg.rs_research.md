# Research: sources/rust/tests/ui/moves/moved-value-on-as-ref-arg.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `moved-value-on-as-ref-arg`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function as_ref`, `function as_mut`, `function foo`, `function qux`, `function bat`, `function baz`, `function main`, `struct Bar`, `impl AsRef<Bar> for Bar`, `impl AsMut<Bar> for Bar`.
- Attributes visible in the source include `#![allow(unused_mut)]`.
- Imported APIs/crates include `std::borrow::{Borrow, BorrowMut}`, `std::convert::{AsMut, AsRef}`.
- Size signal: 38 total line(s), 33 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::borrow::{Borrow, BorrowMut}`; `std::convert::{AsMut, AsRef}`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `run-rustfix`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR use of moved value`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
