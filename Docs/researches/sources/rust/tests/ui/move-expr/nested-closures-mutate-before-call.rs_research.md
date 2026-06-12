# Research: sources/rust/tests/ui/move-expr/nested-closures-mutate-before-call.rs

## Purpose
This UI test exercises move closure parsing and capture semantics through `nested-closures-mutate-before-call`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Attributes visible in the source include `#![allow(incomplete_features)]`, `#![feature(move_expr)]`.
- Notable language/library signals include equality assertions, String values.
- Size signal: 18 total line(s), 13 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Feature gates/unstable attributes: `#![feature(move_expr)]`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot borrow 'x' as mutable because it is also borrowed as immutable`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
