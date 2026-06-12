# Research: sources/rust/tests/ui/issues/issue-4875.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 4875, stored in the issue regression area. It exercises `issue-4875` under run-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: regression test for issue 4875.

## Important APIs/Data Structures
- function `foo`
- function `main`
- struct `Foo`
- Crate-level attributes/directives in code: `#![allow(dead_code)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 14 lines, 156 bytes; report generated from this file only.
