# Research: sources/rust/tests/ui/issues/issue-3447.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 3447, stored in the issue regression area. It exercises `issue-3447` under run-pass and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `addEnd`
- function `main`
- struct `list`
- constant/static `S`
- impl `list<T>`
- Crate-level attributes/directives in code: `#![allow(dead_code)]`, `#![allow(non_snake_case)]`, `#![allow(non_camel_case_types)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include boxed allocation or unsizing. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `use std::cell::RefCell`

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 32 lines, 574 bytes; report generated from this file only.
