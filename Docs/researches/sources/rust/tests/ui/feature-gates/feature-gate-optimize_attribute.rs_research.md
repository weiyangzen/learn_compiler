# Research: sources/rust/tests/ui/feature-gates/feature-gate-optimize_attribute.rs

## Purpose
This UI test verifies that the `optimize_attribute` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: size, speed, none, not_known

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-optimize_attribute.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-optimize_attribute.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (5 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR the `#[optimize]` attribute is an experimental feature; //~^ ERROR the `#[optimize]` attribute is an experimental feature; //~| ERROR malformed `optimize` attribute input [E0539]
