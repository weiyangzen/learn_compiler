# Research: sources/rust/tests/ui/feature-gates/feature-gate-more-maybe-bounds.rs

## Purpose
This UI test verifies that the `auto_traits` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
traits: Trait3; functions: foo, bar, main; attributes: feature(auto_traits, lang_items)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-more-maybe-bounds.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-more-maybe-bounds.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (8 diagnostic marker(s))

Feature attributes under test or enabled for setup: auto_traits, lang_items

Representative diagnostic markers: //~^ ERROR relaxed bounds are not permitted in supertrait bounds; //~| ERROR bound modifier `?` can only be applied to `Sized`; //~^  ERROR relaxed bounds are not permitted in trait object types; //~^ ERROR bound modifier `?` can only be applied to `Sized`
