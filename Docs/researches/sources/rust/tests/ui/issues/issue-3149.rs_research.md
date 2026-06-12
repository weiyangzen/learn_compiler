# Research: sources/rust/tests/ui/issues/issue-3149.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 3149, stored in the issue regression area. It exercises `issue-3149` under check-pass and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `Matrix4`
- function `main`
- struct `Matrix4`
- Crate-level attributes/directives in code: `#![allow(dead_code)]`, `#![allow(non_snake_case)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `check-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `check-pass`.
- Source size: 25 lines, 675 bytes; report generated from this file only.
