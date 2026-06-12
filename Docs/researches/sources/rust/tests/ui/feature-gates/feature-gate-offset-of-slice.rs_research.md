# Research: sources/rust/tests/ui/feature-gates/feature-gate-offset-of-slice.rs

## Purpose
This UI test verifies that the `offset_of_slice` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S, T; functions: main, other, tuple; types: Tup

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::mem::offset_of; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-offset-of-slice.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-offset-of-slice.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR size for values of type `[i32]` cannot be known at compilation time
