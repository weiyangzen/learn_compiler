# Research: sources/rust/tests/ui/lint/must_not_suspend/handled.rs

## Purpose
handled.rs is a run-pass UI test for must_not_suspend lint coverage. It exercises must_not_suspend, run_pass behavior using a compact Rust crate whose comments and attributes define the expected compiler lint behavior.

## Important APIs/Data Structures
- lint controls: must_not_suspend
- crate attributes: #![feature(must_not_suspend)], #![deny(must_not_suspend)]
- item attributes: #[must_not_suspend = "You gotta use Umm's, ya know?"]
- referenced APIs/types: async, await
- declared items: struct Umm, fn bar, fn other, fn uhoh, fn main

## Control Flow
- Source-level flow centers on async/await suspension points.
- Key declarations encountered by the compiler include struct Umm, fn bar, fn other, fn uhoh, fn main.
- Because there are no inline expected diagnostics, the test primarily verifies that compilation reaches the requested pass/run mode without unexpected lint failures.

## Dependencies
- feature gates: must_not_suspend

## Integration Points
- Compiled by the Rust UI test harness from `tests/ui/lint`, with `//@` directives controlling revisions, flags, auxiliary crates, run mode, and annotation requirements.
- Crate/item lint attributes provide the primary integration point with rustc lint-level resolution.

## Risks
- async lowering changes can affect which temporaries are considered live across await

## Test/Build Signals
- UI directives: //@ edition:2018; //@ run-pass
- No inline `//~` diagnostics; success is inferred from check-pass/run-pass or absence of unexpected lint output.
