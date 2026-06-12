# Research: sources/rust/tests/ui/feature-gates/feature-gate-coverage-attribute.rs

## Purpose
This UI test verifies that the `no_coverage` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo; functions: requires_feature_coverage; attributes: feature(no_coverage)

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-coverage-attribute.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-coverage-attribute.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: no_coverage

Representative diagnostic markers: //~ ERROR feature has been removed [E0557]; //~ ERROR the `#[coverage]` attribute is an experimental feature
