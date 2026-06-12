# Research: sources/rust/tests/ui/feature-gates/feature-gate-unsized_fn_params.rs

## Purpose
This UI test verifies that the `unsized_fn_params` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: A; traits: Foo; impls: Foo for A; functions: foo, bar, qux, main; attributes: allow(unused, bare_trait_objects), repr(align(256))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-unsized_fn_params.rs`; revision matrix edition2015 edition2021

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Notable harness directives: //@revisions: edition2015 edition2021; //@[edition2015] edition:2015; //@[edition2021] edition:2021

Representative diagnostic markers: //~ ERROR [E0277]
