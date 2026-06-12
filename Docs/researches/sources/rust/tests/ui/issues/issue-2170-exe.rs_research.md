# Research: sources/rust/tests/ui/issues/issue-2170-exe.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 2170, stored in the issue regression area. It exercises `issue-2170-exe` under run-pass, aux-build:issue-2170-lib.rs and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: let _ = issue_2170_lib::rsrc(2);.

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `extern crate issue_2170_lib`
- `aux-build:issue-2170-lib.rs`

## Integration Points
- Rust UI harness directives: `run-pass`; `aux-build:issue-2170-lib.rs`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `run-pass`, `aux-build:issue-2170-lib.rs`.
- Source size: 8 lines, 133 bytes; report generated from this file only.
