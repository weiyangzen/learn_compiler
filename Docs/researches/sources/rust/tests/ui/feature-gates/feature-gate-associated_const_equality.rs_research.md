# Research: sources/rust/tests/ui/feature-gates/feature-gate-associated_const_equality.rs

## Purpose
This UI test verifies that the `associated_const_equality` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Demo; traits: TraitWAssocConst; impls: TraitWAssocConst for Demo; functions: foo, main; statics: A

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-associated_const_equality.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-associated_const_equality.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR associated const equality is incomplete
