# Research: sources/rust/tests/ui/feature-gates/feature-gate-impl_trait_in_assoc_type.rs

## Purpose
This UI test verifies that the `impl_trait_in_assoc_type` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Mop; traits: Foo; impls: Foo for (), Mop, Foo for fn(); functions: funky, main; types: Bar, Bop

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-impl_trait_in_assoc_type.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-impl_trait_in_assoc_type.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR: `impl Trait` in associated types is unstable; //~| ERROR: unconstrained opaque type; //~| ERROR: inherent associated types are unstable
