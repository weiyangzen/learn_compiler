# Research: sources/rust/tests/ui/issues/issue-28498-must-work-ex2.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 28498, stored in the issue regression area. It exercises `issue-28498-must-work-ex2` under run-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Example taken from RFC 1238 text https://github.com/rust-lang/rfcs/blob/master/text/1238-nonparametric-dropck.md.

## Important APIs/Data Structures
- function `main`
- struct `Concrete`
- struct `Foo`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `use std::cell::Cell`

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- The main risk is accidental broadening or weakening of the regression so it no longer covers the original compiler behavior.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 20 lines, 563 bytes; report generated from this file only.
