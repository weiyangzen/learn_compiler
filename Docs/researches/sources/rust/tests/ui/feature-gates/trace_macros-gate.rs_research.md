# Research: sources/rust/tests/ui/feature-gates/trace_macros-gate.rs

## Purpose
This UI test verifies that the `trace_macros_gate` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; macros: expando

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/trace_macros-gate.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/trace_macros-gate.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (5 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR `trace_macros` is not stable; //~| ERROR trace_macros! accepts only `true` or `false`
