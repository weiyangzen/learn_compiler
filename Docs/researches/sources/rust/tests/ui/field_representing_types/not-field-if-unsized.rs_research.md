# Research: sources/rust/tests/ui/field_representing_types/not-field-if-unsized.rs

## Purpose
This UI test targets field-representing type behavior in `not-field-if-unsized`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: MyStruct; traits: Trait; functions: assert_field, main; attributes: feature(field_projections)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::field::{Field, field_of}; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/not-field-if-unsized.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Znext-solver; expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver

Feature attributes under test or enabled for setup: field_projections

Representative diagnostic markers: //~^ ERROR: the trait bound `field_of!(MyStruct, 0): std::field::Field` is not satisfied [E0277]; //~^ ERROR: the trait bound `field_of!(MyStruct, 1): std::field::Field` is not satisfied [E0277]
