# Research: sources/rust/tests/ui/feature-gates/feature-gate-diagnostic-on-const.rs

## Purpose
This UI test verifies that the `diagnostic_on_const` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: foo, main; statics: fn

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
aux-build crates diagnostic-on-const.rs; extern crates diagnostic_on_const; imports diagnostic_on_const::Foo

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-diagnostic-on-const.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-diagnostic-on-const.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
auxiliary crates: diagnostic-on-const.rs; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ aux-build: diagnostic-on-const.rs

Representative diagnostic markers: //~^ ERROR: cannot call non-const operator in constant functions
