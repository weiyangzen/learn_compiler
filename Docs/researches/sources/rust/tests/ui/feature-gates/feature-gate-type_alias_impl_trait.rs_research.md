# Research: sources/rust/tests/ui/feature-gates/feature-gate-type_alias_impl_trait.rs

## Purpose
This UI test verifies that the `type_alias_impl_trait` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Bar; functions: define, define2, define3, define3_1, define4, main; types: Foo, Foo2, Foo3, Foo4, Foo5

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::fmt::Debug; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-type_alias_impl_trait.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-type_alias_impl_trait.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (11 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR `impl Trait` in type aliases is unstable; //~ ERROR use of unstable library feature `type_alias_impl_trait`; //~^ ERROR unconstrained opaque type
