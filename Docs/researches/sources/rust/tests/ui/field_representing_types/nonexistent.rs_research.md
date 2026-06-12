# Research: sources/rust/tests/ui/field_representing_types/nonexistent.rs

## Purpose
This UI test targets field-representing type behavior in `nonexistent`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: Struct; enums: Enum; unions: Union; traits: Trait; functions: main, generic; attributes: feature(field_projections)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::field::field_of; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/nonexistent.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Znext-solver; expected diagnostics are encoded inline (20 diagnostic marker(s))

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver

Feature attributes under test or enabled for setup: field_projections

Representative diagnostic markers: //~ ERROR: no field `other` on type `Struct` [E0609]; //~ ERROR: no field `0` on type `Struct` [E0609]; //~ ERROR: no field `other` on type `Union` [E0609]; //~ ERROR: no field `0` on type `Union` [E0609]; //~ ERROR: no field `other` on type `Enum` [E0609]; //~ ERROR: no field `0` on type `Enum` [E0609]; plus 13 more
