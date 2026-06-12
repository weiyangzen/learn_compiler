# Research: sources/rust/tests/ui/feature-gates/gated-bad-feature.rs

## Purpose
This UI test verifies that the `foo_bar_baz` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: feature(foo_bar_baz, foo(bar), foo = "baz", foo), feature, feature(test_removed_feature)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/gated-bad-feature.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/gated-bad-feature.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Feature attributes under test or enabled for setup: foo_bar_baz, foo(bar), foo = "baz", foo, test_removed_feature

Representative diagnostic markers: //~^ ERROR malformed `feature`; //~| ERROR malformed `feature`; //~| ERROR unknown feature `foo`; //~| ERROR unknown feature `foo_bar_baz`; //~ ERROR malformed `feature` attribute; //~ ERROR: feature has been removed
