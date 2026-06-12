# Research: sources/rust/tests/ui/feature-gates/feature-gate-min_const_fn.rs

## Purpose
This UI test verifies that the `min_const_fn` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
traits: Foo, Bar; impls: Foo for u32, dyn Bar; functions: foo, bar, baz, main; macros: constant; statics: fn, FOO, BAR

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-min_const_fn.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-min_const_fn.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR functions in traits cannot be declared const; //~ ERROR functions in trait impls cannot be declared const
