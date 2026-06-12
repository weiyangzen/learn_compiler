# Research: sources/rust/tests/ui/feature-gates/feature-gate-min-generic-const-args.rs

## Purpose
This UI test verifies that the `min_generic_const_args` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
traits: Trait; functions: foo, main; types: const

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-min-generic-const-args.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-min-generic-const-args.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR: associated `type const` are unstable [E0658]; //~| ERROR: `type const` syntax is experimental [E0658]; //~^ ERROR generic parameters may not be used in const operations
