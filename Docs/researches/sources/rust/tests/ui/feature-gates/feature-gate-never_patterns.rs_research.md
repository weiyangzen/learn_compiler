# Research: sources/rust/tests/ui/feature-gates/feature-gate-never_patterns.rs

## Purpose
This UI test verifies that the `never_patterns` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
enums: Void; functions: main; attributes: cfg(false)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; pattern matching participates in the checked behavior; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::ptr::NonNull; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-never_patterns.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-never_patterns.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (13 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR `!` patterns are experimental; //~^ ERROR unexpected `,` in pattern; //~^ ERROR `match` arm with no body; //~| ERROR a guard on a never pattern will never be run
