# Research: sources/rust/tests/ui/issues/issue-24687-embed-debuginfo/main.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 24687, stored in the issue regression area. It exercises `main` under run-pass, aux-build:issue-24687-lib.rs, compile-flags:-g and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Create a `D`, which has a destructor whose body will be codegen'ed into the generated code here, and thus the local debuginfo will.

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `extern crate issue_24687_lib as d`
- `aux-build:issue-24687-lib.rs`
- `compile-flags:-g`

## Integration Points
- Rust UI harness directives: `run-pass`; `aux-build:issue-24687-lib.rs`; `compile-flags:-g`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `run-pass`, `aux-build:issue-24687-lib.rs`, `compile-flags:-g`.
- Source size: 13 lines, 376 bytes; report generated from this file only.
