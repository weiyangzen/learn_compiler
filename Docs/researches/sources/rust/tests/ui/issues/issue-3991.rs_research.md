# Research: sources/rust/tests/ui/issues/issue-3991.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 3991, stored in the issue regression area. It exercises `issue-3991` under check-pass and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `method_push_local`
- function `main`
- struct `HasNested`
- impl `HasNested`
- Crate-level attributes/directives in code: `#![allow(dead_code)]`.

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
- Source size: 15 lines, 200 bytes; report generated from this file only.
