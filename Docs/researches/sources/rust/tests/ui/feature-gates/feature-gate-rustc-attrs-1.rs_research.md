# Research: sources/rust/tests/ui/feature-gates/feature-gate-rustc-attrs-1.rs

## Purpose
This UI test verifies that the `rustc_attrs_1` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo; enums: E; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-rustc-attrs-1.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-rustc-attrs-1.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR use of an internal attribute [E0658]; //~| NOTE the `#[rustc_nonnull_optimization_guaranteed]` attribute is an internal implementation detail that will never be stable; //~| NOTE  the `#[rustc_nonnull_optimization_guaranteed]` attribute is just used to document guaranteed niche optimizations in the standard library; //~| NOTE the compiler does not even check whether the type indeed is being non-null-optimized; it is your responsibility to ensure that the attrib...; //~| NOTE the `#[rustc_dump_variances]` attribute is an internal implementation detail that will never be stable; //~| NOTE the `#[rustc_dump_variances]` attribute is used for rustc unit tests
