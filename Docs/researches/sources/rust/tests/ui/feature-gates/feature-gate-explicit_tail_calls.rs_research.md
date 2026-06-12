# Research: sources/rust/tests/ui/feature-gates/feature-gate-explicit_tail_calls.rs

## Purpose
This UI test verifies that the `explicit_tail_calls` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: you, bottom, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-explicit_tail_calls.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-explicit_tail_calls.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present
