# Research: sources/rust/tests/ui/feature-gates/feature-gate-contracts.rs

## Purpose
This UI test verifies that the `contracts` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: requires_needs_it, ensures_needs_it

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-contracts.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-contracts.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~^^  ERROR use of unstable library feature `contracts`
