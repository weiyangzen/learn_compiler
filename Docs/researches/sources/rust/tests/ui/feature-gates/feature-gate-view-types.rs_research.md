# Research: sources/rust/tests/ui/feature-gates/feature-gate-view-types.rs

## Purpose
This UI test verifies that the `view_types` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo; functions: bar, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-view-types.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-view-types.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR view types are experimental; //~| ERROR view types are experimental; //~^ ERROR cannot borrow `foo` as mutable more than once at a time
