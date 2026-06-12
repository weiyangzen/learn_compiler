# Research: sources/rust/tests/ui/field_representing_types/sized.rs

## Purpose
This UI test targets field-representing type behavior in `sized`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: MyDST, Generic; functions: generic, ok, main, impls_field; attributes: feature(field_projections)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::field::{Field, field_of}, std::fmt::Debug; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/sized.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Znext-solver; expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver

Feature attributes under test or enabled for setup: field_projections

Representative diagnostic markers: //~^ ERROR: the trait bound `field_of!(Generic<T>, count): std::field::Field` is not satisfied [E0277]; //~^ ERROR: the trait bound `field_of!(Generic<T>, last): std::field::Field` is not satisfied [E0277]; //~^ ERROR: the trait bound `field_of!(MyDST, count): std::field::Field` is not satisfied [E0277]; //~^ ERROR: the trait bound `field_of!(MyDST, last): std::field::Field` is not satisfied [E0277]
