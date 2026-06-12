# Research: sources/rust/tests/ui/field_representing_types/weird-impls.rs

## Purpose
This UI test targets field-representing type behavior in `weird-impls`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: MyStruct, MyStruct2, MyField; impls: Drop for field_of!(MyStruct, 0), Send for field_of!(MyStruct, 0), Field for field_of!(MyStruct2, 0), Field for MyField; functions: drop, main; types: Base, Type; statics: OFFSET; attributes: feature(field_projections), repr(packed)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::field::{Field, field_of}; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/weird-impls.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
compile flags: -Znext-solver; expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver

Feature attributes under test or enabled for setup: field_projections

Representative diagnostic markers: //~^ ERROR: the `Drop` trait may only be implemented for local structs, enums, and unions [E0120]; //~^ ERROR: cross-crate traits with a default impl, like `Send`, can only be implemented for a struct/enum type defined in the current crate [E0321]; //~^ ERROR: explicit impls for the `Field` trait are not permitted [E0322]
