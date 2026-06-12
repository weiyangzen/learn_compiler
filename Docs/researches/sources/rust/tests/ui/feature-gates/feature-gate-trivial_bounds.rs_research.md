# Research: sources/rust/tests/ui/feature-gates/feature-gate-trivial_bounds.rs

## Purpose
This UI test verifies that the `trivial_bounds` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S, Dst, TwoStrs; enums: E; unions: U; traits: Foo, T, A; impls: Foo for () where i32: Foo, A for i32; functions: test, generic_function, f, use_op, use_for, unsized_local, and 3 more; types: Y; attributes: allow(unused), allow(type_alias_bounds)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-trivial_bounds.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-trivial_bounds.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (11 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR
