# Research: sources/rust/tests/ui/issues/issue-52705/main.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 52705, stored in the issue regression area. It exercises `main` under run-pass, aux-build:png2.rs, compile-flags:--extern png2, edition:2018 and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `foo`
- function `main`
- Crate-level attributes/directives in code: `#![allow(dead_code)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `mod png {`
- `use png2 as png_ext`
- `aux-build:png2.rs`
- `compile-flags:--extern png2`
- `edition:2018`

## Integration Points
- Rust UI harness directives: `run-pass`; `aux-build:png2.rs`; `compile-flags:--extern png2`; `edition:2018`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Edition-specific resolution or method lookup changes can alter the expected behavior.
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `run-pass`, `aux-build:png2.rs`, `compile-flags:--extern png2`, `edition:2018`.
- Source size: 15 lines, 250 bytes; report generated from this file only.
