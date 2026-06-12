# Research: sources/rust/tests/ui/feature-gates/feature-gate-diagnostic-on-unmatch-args.rs

## Purpose
This UI test verifies that the `diagnostic_on_unmatch_args` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; macros: pair

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-diagnostic-on-unmatch-args.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-diagnostic-on-unmatch-args.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Representative diagnostic markers: //~^ NOTE when calling this macro; //~^ NOTE while trying to match `,`; //~^ ERROR unexpected end of macro invocation; //~| NOTE missing tokens in macro arguments
