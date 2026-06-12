# Research: sources/rust/tests/ui/issues/issue-2989.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 2989, stored in the issue regression area. It exercises `issue-2989` under run-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: the position of this function is significant! - if it comes before methods then it works, if it comes after it then it doesn't!.

## Important APIs/Data Structures
- function `to_bytes`
- function `to_bools`
- function `main`
- struct `Storage`
- trait `methods`
- impl `methods for ()`
- Crate-level attributes/directives in code: `#![allow(non_camel_case_types)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include runtime equality assertions, for-loop desugaring, collection/inference behavior. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Representative expected warnings: `trait methods { //~ WARN trait `methods` is never used`.
- Source size: 36 lines, 862 bytes; report generated from this file only.
