# Research: sources/rust/tests/ui/label/continue-pointing-to-block-ice-113379.rs

## Purpose
This file is a focused Rust compiler UI test in the label/control-flow UI test area. It exercises `continue-pointing-to-block-ice-113379` under edition:2015 and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: ! Regression test for ICE #113379. Liveness linting assumes that `continue`s all point to loops. ! This tests that if a `continue` points to a block, we don't run liveness lints..

## Important APIs/Data Structures
- function `f999`

## Control Flow
The file defines helper functions or exported entry points that are type-checked by the UI harness; execution occurs only when the file is marked run-pass. Notable exercised operations include continue/control-flow labels, async lowering. Expected-failure annotations appear on 4 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `edition:2015`

## Integration Points
- Rust UI harness directives: `edition:2015`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition:2015`.
- Representative expected errors: `//~^ ERROR `async fn` is not permitted in Rust 2015` | `//~^ ERROR mismatched types` | `//~^ ERROR `continue` pointing to a labeled block` | `//~^ ERROR `main` function not found`.
- Source size: 13 lines, 459 bytes; report generated from this file only.
