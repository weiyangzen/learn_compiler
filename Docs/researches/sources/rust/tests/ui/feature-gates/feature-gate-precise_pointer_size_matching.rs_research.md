# Research: sources/rust/tests/ui/feature-gates/feature-gate-precise_pointer_size_matching.rs

## Purpose
This UI test verifies that the `precise_pointer_size_matching` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-precise_pointer_size_matching.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-precise_pointer_size_matching.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (8 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR non-exhaustive patterns: `usize::MAX..` not covered; //~| NOTE pattern `usize::MAX..` not covered; //~| NOTE the matched value is of type `usize`; //~| NOTE `usize::MAX` is not treated as exhaustive, so half-open ranges are necessary to match exhaustively; //~^ ERROR non-exhaustive patterns: `..isize::MIN` and `isize::MAX..` not covered; //~| NOTE patterns `..isize::MIN` and `isize::MAX..` not covered; plus 2 more
