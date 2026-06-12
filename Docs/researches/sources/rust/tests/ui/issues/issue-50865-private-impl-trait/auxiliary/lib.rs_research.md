# Research: sources/rust/tests/ui/issues/issue-50865-private-impl-trait/auxiliary/lib.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 50865, stored in the issue regression area. It exercises `lib` under revisions: default miropt and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `bar`
- function `hide_foo`
- function `foo`
- impl `Fn()`
- Crate-level attributes/directives in code: `#![crate_type = "lib"]`.

## Control Flow
The file defines helper functions or exported entry points that are type-checked by the UI harness; execution occurs only when the file is marked run-pass. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- `revisions: default miropt`

## Integration Points
- Rust UI harness directives: `revisions: default miropt`; `[miropt]compile-flags: -Z mir-opt-level=3`.
- This is an auxiliary crate/source used by a sibling UI test; integration is through `aux-build` or explicit extern crate use in the paired main test.

## Risks
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `revisions: default miropt`.
- Source size: 18 lines, 442 bytes; report generated from this file only.
