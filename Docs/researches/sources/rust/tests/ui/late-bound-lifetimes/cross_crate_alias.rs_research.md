# Research: sources/rust/tests/ui/late-bound-lifetimes/cross_crate_alias.rs

## Purpose
This file is a focused Rust compiler UI test in the late-bound lifetime UI test area. It exercises `cross_crate_alias` under aux-build:upstream_alias.rs, check-pass and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `foo`
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Successful parsing/type-checking or the configured compile mode is the key flow signal.

## Dependencies
- `extern crate upstream_alias`
- `aux-build:upstream_alias.rs`

## Integration Points
- Rust UI harness directives: `aux-build:upstream_alias.rs`; `check-pass`.
- Cross-crate behavior is part of the test surface, so crate names and artifact paths must remain consistent with the harness directives.

## Risks
- Auxiliary crate coupling means changes to crate names, visibility, or build order can break the paired test.

## Test/Build Signals
- Harness mode/directives: `aux-build:upstream_alias.rs`, `check-pass`.
- Source size: 10 lines, 200 bytes; report generated from this file only.
