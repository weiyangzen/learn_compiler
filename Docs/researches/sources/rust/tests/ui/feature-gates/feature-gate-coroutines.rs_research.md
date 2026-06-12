# Research: sources/rust/tests/ui/feature-gates/feature-gate-coroutines.rs

## Purpose
This UI test verifies that the `coroutines` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main, foo; attributes: cfg(false)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-coroutines.rs`; revision matrix e2024 none

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (9 diagnostic marker(s))

Notable harness directives: //@ revisions: e2024 none; //@[e2024] edition: 2024

Representative diagnostic markers: //~ ERROR yield syntax is experimental; //~^ ERROR yield expression outside of coroutine literal; //~^^ ERROR yield syntax is experimental; //~^^^ ERROR `yield` can only be used; //~^ ERROR yield syntax is experimental; //~^^ ERROR `yield` can only be used
