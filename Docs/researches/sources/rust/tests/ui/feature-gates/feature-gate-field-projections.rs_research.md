# Research: sources/rust/tests/ui/feature-gates/feature-gate-field-projections.rs

## Purpose
This UI test verifies that the `field_projections` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo; functions: project_ref, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::field::{Field, field_of}, std::ptr; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-field-projections.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-field-projections.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (8 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR: use of unstable library feature `field_projections` [E0658]; //~^ ERROR: use of unstable library feature `field_projections` [E0658]
