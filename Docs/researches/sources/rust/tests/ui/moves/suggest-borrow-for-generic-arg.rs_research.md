# Research: sources/rust/tests/ui/moves/suggest-borrow-for-generic-arg.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `suggest-borrow-for-generic-arg`. The leading in-file note says: ! Test suggestions to borrow generic arguments instead of moving. Tests for other instances of. It is primarily expected diagnostic coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function test_write`, `function test_read`, `function test_projections`, `function main`.
- Attributes visible in the source include `#![allow(unused_mut)]`.
- Imported APIs/crates include `std::io::{self, Write}`.
- Notable language/library signals include Result types.
- Size signal: 47 total line(s), 39 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include for loops, question-mark propagation.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::io::{self, Write}`.
- Edition/test mode directives: `edition: 2021`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.

## Test/Build Signals
- Harness directives present: `run-rustfix`; `aux-crate:aux=suggest-borrow-for-generic-arg-aux.rs`; `edition: 2021`.
- Expected diagnostic annotations found: 11 distinct annotation(s). Representative annotations: `HELP consider borrowing 'stdout'`; `ERROR borrow of moved value: 'stdout'`; `HELP consider mutably borrowing 'buf'`; `HELP consider cloning the value`; `ERROR borrow of moved value: 'buf'`; ...
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
