# Research: sources/rust/tests/ui/issues/issue-3220.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 3220, stored in the issue regression area. It exercises `issue-3220` under run-pass and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `drop`
- function `thing`
- function `f`
- function `main`
- struct `thing`
- impl `Drop for thing`
- impl `thing`
- Crate-level attributes/directives in code: `#![allow(dead_code)]`, `#![allow(non_camel_case_types)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 24 lines, 292 bytes; report generated from this file only.
