# Research: sources/rust/tests/ui/issues/issue-3979-xcrate.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 3979, stored in the issue regression area. It exercises `issue-3979-xcrate` under run-pass, aux-build:issue-3979-traits.rs and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `SetX`
- function `X`
- function `main`
- struct `Point`
- impl `Positioned for Point`
- impl `Movable for Point`
- Crate-level attributes/directives in code: `#![allow(dead_code)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include runtime equality assertions, for-loop desugaring. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `extern crate issue_3979_traits`
- `use issue_3979_traits::{Positioned, Movable}`
- `aux-build:issue-3979-traits.rs`

## Integration Points
- Rust UI harness directives: `run-pass`; `aux-build:issue-3979-traits.rs`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `run-pass`, `aux-build:issue-3979-traits.rs`.
- Source size: 25 lines, 453 bytes; report generated from this file only.
