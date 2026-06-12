# Research: sources/rust/tests/ui/feature-gates/feature-gate-async-trait-bounds.rs

## Purpose
This UI test verifies that the `async_trait_bounds` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: test, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; async lowering is part of the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-async-trait-bounds.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-async-trait-bounds.stderr`; edition coverage 2021

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ edition: 2021

Representative diagnostic markers: //~^ ERROR `async` trait bounds are unstable
