# Research: sources/rust/tests/ui/feature-gates/feature-gate-freeze-impls.rs

## Purpose
This UI test verifies that the `freeze` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo, Bar; impls: Freeze for Foo, !Freeze for Bar; functions: main; attributes: feature(freeze, negative_impls)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::marker::Freeze; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-freeze-impls.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-freeze-impls.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: freeze, negative_impls

Representative diagnostic markers: //~^ ERROR explicit impls for the `Freeze` trait are not permitted
