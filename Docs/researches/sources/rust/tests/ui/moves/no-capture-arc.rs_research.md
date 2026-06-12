# Research: sources/rust/tests/ui/moves/no-capture-arc.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `no-capture-arc`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Imported APIs/crates include `std::sync::Arc`, `std::thread`.
- Notable language/library signals include equality assertions, printing, vector macro use.
- Size signal: 16 total line(s), 11 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include question-mark propagation, closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- Imports/crates referenced in source: `std::sync::Arc`; `std::thread`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- No explicit harness directives were found; default UI compile behavior applies.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR the type 'Arc' does not implement 'Copy'`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
