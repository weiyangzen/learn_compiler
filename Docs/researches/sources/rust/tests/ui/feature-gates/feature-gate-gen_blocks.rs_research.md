# Research: sources/rust/tests/ui/feature-gates/feature-gate-gen_blocks.rs

## Purpose
This UI test verifies that the `gen_blocks` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: test_gen, test_async_gen, main, foo; attributes: cfg(false)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; async lowering is part of the checked behavior

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-gen_blocks.rs`; revision matrix e2015 middle e2024

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present

Notable harness directives: //@ revisions: e2015 middle e2024; //@[e2015] edition: 2015; //@[middle] edition: 2018..2024; //@[e2024] edition: 2024
