# Research: sources/rust/tests/ui/issues/issue-2631-b.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 2631, stored in the issue regression area. It exercises `issue-2631-b` under run-pass, aux-build:issue-2631-a.rs and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `extern crate req`
- `use req::request`
- `use std::cell::RefCell`
- `use std::collections::HashMap`
- `use std::rc::Rc`
- `aux-build:issue-2631-a.rs`

## Integration Points
- Rust UI harness directives: `run-pass`; `aux-build:issue-2631-a.rs`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `run-pass`, `aux-build:issue-2631-a.rs`.
- Source size: 17 lines, 347 bytes; report generated from this file only.
