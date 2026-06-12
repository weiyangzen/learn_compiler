# Research: sources/rust/tests/ui/feature-gates/feature-gate-pin_ergonomics.rs

## Purpose
This UI test verifies that the `pin_ergonomics` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo, Sugar; impls: Foo, Drop for Foo, Drop for Sugar; functions: foo, foo_sugar, foo_sugar_const, pin_drop, drop, foo_const, and 6 more; attributes: allow(dead_code), cfg(false)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::pin::Pin; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-pin_ergonomics.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-pin_ergonomics.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (37 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR the `#[pin_v2]` attribute is an experimental feature; //~ ERROR pinned reference syntax is experimental; //~^ ERROR not all trait items implemented, missing: `drop`; //~^ ERROR use of unstable library feature `pin_ergonomics` [E0658]; //~ ERROR use of moved value: `x`; //~^ ERROR pinned reference syntax is experimental; plus 1 more
