# Research: sources/rust/tests/ui/issues/issue-30018-panic.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 30018, stored in the issue regression area. It exercises `issue-30018-panic` under run-pass, needs-unwind and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Regression test for Issue #30018. This is very similar to the original reported test, except that the panic is wrapped in a.

## Important APIs/Data Structures
- function `drop`
- function `foo`
- function `main`
- struct `Foo`
- impl `Drop for Foo`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include panic path, for-loop desugaring. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `use std::thread`

## Integration Points
- Rust UI harness directives: `run-pass`; `needs-unwind`; `needs-threads`; `ignore-backends: gcc`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `run-pass`, `needs-unwind`.
- Source size: 27 lines, 557 bytes; report generated from this file only.
