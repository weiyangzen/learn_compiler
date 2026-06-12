# Research: sources/rust/tests/ui/fn/implied-bounds-unnorm-associated-type-5.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `implied-bounds-unnorm-associated-type-5`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: Trait; impls: Trait<'a> for T; functions: f, main; types: Type

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/implied-bounds-unnorm-associated-type-5.rs`; paired stderr baseline `sources/rust/tests/ui/fn/implied-bounds-unnorm-associated-type-5.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR the parameter type `T` may not live long enough; //~| ERROR the parameter type `T` may not live long enough; //~ ERROR cannot move out of `x`
