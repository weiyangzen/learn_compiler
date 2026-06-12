# Research: sources/rust/tests/ui/issues/issue-28498-ugeh-ex1.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 28498, stored in the issue regression area. It exercises `issue-28498-ugeh-ex1` under run-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Example taken from RFC 1238 text https://github.com/rust-lang/rfcs/blob/master/text/1238-nonparametric-dropck.md.

## Important APIs/Data Structures
- function `drop`
- function `main`
- struct `Concrete`
- struct `Foo`
- impl `Drop for Foo<T>`
- Feature gates: `dropck_eyepatch`.
- Crate-level attributes/directives in code: `#![feature(dropck_eyepatch)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring, unsafe code path. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `use std::cell::Cell`

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 27 lines, 695 bytes; report generated from this file only.
