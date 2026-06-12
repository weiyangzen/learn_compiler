# Research: sources/rust/tests/ui/feature-gates/feature-gate-offset-of-enum.rs

## Purpose
This UI test verifies that the `offset_of_enum` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
enums: Alpha; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::mem::offset_of; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-offset-of-enum.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-offset-of-enum.stderr`; edition coverage 2015

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ edition:2015

Representative diagnostic markers: //~ ERROR expected type, found variant `Alpha::One`; //~ ERROR `One` is an enum variant; expected field at end of `offset_of`; //~| ERROR using enums in offset_of is experimental; //~ ERROR using enums in offset_of is experimental
