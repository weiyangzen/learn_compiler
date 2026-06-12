# Research: sources/rust/tests/ui/issues/issue-74236/main.rs

## Purpose
This file is a focused Rust compiler UI regression test for issue 74236, stored in the issue regression area. It exercises `main` under edition:2018, aux-build:dep.rs, compile-flags:--extern dep and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Trigger an error that will print the path of dep::private::Pub (as "dep::Renamed")..

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `edition:2018`
- `aux-build:dep.rs`
- `compile-flags:--extern dep`

## Integration Points
- Rust UI harness directives: `edition:2018`; `aux-build:dep.rs`; `compile-flags:--extern dep`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Edition-specific resolution or method lookup changes can alter the expected behavior.
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `edition:2018`, `aux-build:dep.rs`, `compile-flags:--extern dep`.
- Representative expected errors: `//~^ ERROR mismatched types`.
- Source size: 9 lines, 234 bytes; report generated from this file only.
