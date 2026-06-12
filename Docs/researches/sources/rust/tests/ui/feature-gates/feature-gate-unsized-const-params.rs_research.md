# Research: sources/rust/tests/ui/feature-gates/feature-gate-unsized-const-params.rs

## Purpose
This UI test verifies that the `min_adt_const_params` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-unsized-const-params.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-unsized-const-params.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Feature attributes under test or enabled for setup: min_adt_const_params, unsized_const_params

Representative diagnostic markers: //~^ ERROR: `[u8]` is forbidden as the type of a const generic parameter; //~| HELP: add `#![feature(min_adt_const_params)]` to the crate; //~| HELP: add `#![feature(unsized_const_params)]` to the crate
