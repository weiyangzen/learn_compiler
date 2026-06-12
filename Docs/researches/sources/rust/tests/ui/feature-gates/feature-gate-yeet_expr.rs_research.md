# Research: sources/rust/tests/ui/feature-gates/feature-gate-yeet_expr.rs

## Purpose
This UI test verifies that the `yeet_expr` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: demo, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-yeet_expr.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-yeet_expr.stderr`; edition coverage 2018

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ edition: 2018

Representative diagnostic markers: //~ ERROR `do yeet` expression is experimental
