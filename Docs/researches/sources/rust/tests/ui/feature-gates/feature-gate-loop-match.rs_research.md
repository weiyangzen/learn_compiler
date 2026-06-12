# Research: sources/rust/tests/ui/feature-gates/feature-gate-loop-match.rs

## Purpose
This UI test verifies that the `loop_match` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
enums: State; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-loop-match.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-loop-match.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Feature attributes under test or enabled for setup: loop_match

Representative diagnostic markers: //~ ERROR the `#[loop_match]` attribute is an experimental feature; //~^ ERROR the `#[const_continue]` attribute is an experimental feature
