# Research: sources/rust/tests/ui/feature-gates/feature-gate-sanitize.rs

## Purpose
This UI test verifies that the `no_sanitize` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: feature(no_sanitize)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-sanitize.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-sanitize.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: no_sanitize

Representative diagnostic markers: //~ ERROR feature has been removed; //~^ ERROR the `#[sanitize]` attribute is an experimental feature
