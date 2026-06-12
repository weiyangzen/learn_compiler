# Research: sources/rust/tests/ui/move-expr/borrow-only.rs

## Purpose
This UI test exercises move closure parsing and capture semantics through `borrow-only`. It is primarily compile-pass coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function main`.
- Attributes visible in the source include `#![allow(incomplete_features)]`, `#![feature(move_expr)]`.
- Notable language/library signals include printing, vector macro use.
- Size signal: 14 total line(s), 11 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include question-mark propagation, closures.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- Feature gates/unstable attributes: `#![feature(move_expr)]`.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.
- Unstable features or unsafe constructs are present, so validation may depend on nightly-only language behavior.

## Test/Build Signals
- Harness directives present: `check-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
