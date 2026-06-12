# Research: sources/rust/tests/ui/moves/suggest-clone.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `suggest-clone`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function foo`, `function main`, `struct Foo`, `impl Foo`.
- Attributes visible in the source include `#[derive(Clone)]`.
- Size signal: 12 total line(s), 10 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control flow is minimal; the test relies mainly on item declarations, type relationships, or single-expression bodies.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- Inline diagnostic markers attach expected compiler messages to specific statements or declarations.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against expected stderr diagnostics, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Diagnostic text, span placement, or suggestion applicability can drift when type checking, borrow checking, parser recovery, or MIR diagnostics change.

## Test/Build Signals
- Harness directives present: `run-rustfix`.
- Expected diagnostic annotations found: 1 distinct annotation(s). Representative annotations: `ERROR cannot move out`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
