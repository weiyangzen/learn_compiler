# Research: sources/rust/tests/ui/feature-gates/feature-gate-with_negative_coherence.rs

## Purpose
This UI test verifies that the `with_negative_coherence` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
traits: Foo; impls: Foo for T, Foo for &T; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-with_negative_coherence.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-with_negative_coherence.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR conflicting implementations of trait `Foo` for type `&_` [E0119]
