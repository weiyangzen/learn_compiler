# Research: sources/rust/tests/ui/feature-gates/feature-gate-default-field-values.rs

## Purpose
This UI test verifies that the `generic_const_exprs` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S, Foo, Qux, Opt; enums: Bar, OptEnum; unions: U; traits: T; impls: Qux<A, C>, T for Qux<A, C>; functions: foo, main; statics: S, K, fn; attributes: feature(generic_const_exprs), allow(unused_variables, dead_code, incomplete_features)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-default-field-values.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-default-field-values.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (31 diagnostic marker(s))

Feature attributes under test or enabled for setup: generic_const_exprs

Representative diagnostic markers: //~ ERROR default values on fields are experimental; //~ ERROR the `#[default]` attribute may only be used on unit enum variants; //~ ERROR base expression required after `..`; //~^ ERROR base expression required after `..`
