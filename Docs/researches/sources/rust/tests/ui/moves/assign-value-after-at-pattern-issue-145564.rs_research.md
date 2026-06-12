# Research: sources/rust/tests/ui/moves/assign-value-after-at-pattern-issue-145564.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `assign-value-after-at-pattern-issue-145564`. It is primarily expected diagnostic coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Attributes visible in the source include `#![allow(unused_variables)]`.
- Notable language/library signals include printing.
- Size signal: 20 total line(s), 14 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include question-mark propagation.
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
- Expected diagnostic annotations found: 5 distinct annotation(s). Representative annotations: `ERROR used binding 'x' isn't initialized`; `ERROR used binding 'a' isn't initialized`; `ERROR used binding 'c' isn't initialized`; `ERROR used binding 'e' isn't initialized`; `ERROR used binding 'y' isn't initialized`.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
