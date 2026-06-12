# Research: sources/rust/tests/ui/feature-gates/feature-gate-supertrait-item-shadowing.rs

## Purpose
This UI test verifies that the `supertrait_item_shadowing` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
traits: Sup, Trait; impls: Sup for i32, Trait for i32; functions: method, poly, concrete, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-supertrait-item-shadowing.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-supertrait-item-shadowing.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR multiple applicable items in scope
