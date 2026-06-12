# Research: sources/rust/tests/ui/mir/reset-discriminant-drop-flag-on-partial-move.rs

## Purpose
This UI test exercises MIR construction, validation, optimization, or codegen behavior through `reset-discriminant-drop-flag-on-partial-move`. The leading in-file note says: ! Regression test for <https://github.com/rust-lang/rust/issues/38437>. It is primarily compile-pass coverage, with the source itself serving as a compact regression case.

## Important APIs/Data Structures
- Primary Rust items declared here: `function drop`, `function main`, `struct Good`, `struct Void`, `enum E`, `impl Drop for Good`, `impl Drop for Void`.
- Attributes visible in the source include `#![allow(dead_code)]`, `#[inline(never)]`.
- Notable language/library signals include printing.
- Size signal: 48 total line(s), 40 nonblank line(s), which keeps the regression focused on a narrow compiler surface.

## Control Flow
- Control-flow constructs present include match expressions, conditional branches, loop expressions, for loops, explicit returns, panic paths, explicit drops.
- `main` is present and acts as the executable or compile-check entry point for the UI harness.
- The absence of inline error markers means the important flow signal is successful compilation, running, or stable MIR/debug output generation.

## Dependencies
- The file is self-contained apart from the standard/core library items implied by the Rust code and the UI test harness.

## Integration Points
The test integrates with MIR build/typeck/validation and, for codegen-oriented cases, the backend path exercised by UI tests. Its observable contract is the UI harness comparison against pass/build output expectations, shaped by the source annotations and any directives embedded at the top of the file.

## Risks
- Because this is a pass/build-style regression, the main risk is an internal compiler error, changed MIR/codegen behavior, or an accidentally introduced diagnostic.

## Test/Build Signals
- Harness directives present: `run-pass`.
- No inline diagnostic annotations were found, so success is inferred from compile/run/build directives or default pass expectations.
- Report generated from the listed source file only; no checklist state or unrelated project files were used.
