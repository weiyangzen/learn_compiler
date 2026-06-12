# Research: sources/rust/tests/ui/moves/move-3-unique.rs

## Purpose
This UI test exercises move analysis, borrow checking, and diagnostics through `move-3-unique`. It is primarily compile-pass coverage, using a small Rust program to lock down compiler output or absence of regressions.

## Important APIs/Data Structures
- Primary Rust items declared here: `function test`, `function main`, `struct Triple`.
- Attributes visible in the source include `#![allow(unused_mut)]`, `#![allow(dead_code)]`, `#[derive(Clone)]`.
- Notable language/library signals include equality assertions, Box pointers.
- Size signal: 26 total line(s), 22 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include conditional branches, for loops, explicit returns.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with HIR lowering, capture analysis, move analysis, and borrow checker diagnostics. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.

## Test/Build Signals
- Harness directives present: `run-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
