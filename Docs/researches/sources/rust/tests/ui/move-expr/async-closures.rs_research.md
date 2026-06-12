# Research: sources/rust/tests/ui/move-expr/async-closures.rs

## Purpose
This UI test exercises move closure parsing and capture semantics through `async-closures`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Attributes visible in the source include `#![allow(incomplete_features)]`, `#![feature(move_expr)]`.
- Notable language/library signals include String values.
- Size signal: 12 total line(s), 10 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include async blocks/functions, closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Edition/test mode directives: `edition: 2021`.
- Feature gates/unstable attributes: `#![feature(move_expr)]`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Edition-specific parsing or capture semantics are part of the contract.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `edition: 2021`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR 'move(expr)' is only supported in plain closures`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
