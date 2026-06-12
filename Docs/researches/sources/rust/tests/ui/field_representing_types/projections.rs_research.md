# Research: sources/rust/tests/ui/field_representing_types/projections.rs

## Purpose
This UI test targets field-representing type behavior in `projections`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: Struct; traits: Trait, Special, Constraint; impls: Trait for Struct, Special for Struct; functions: main, with_constraint1, with_constraint2, with_constraint3, with_constraint_invalid_field; types: Alias, Assoc; attributes: feature(field_projections, freeze)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::field::field_of; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/projections.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Znext-solver; expected diagnostics are encoded inline (5 diagnostic marker(s))

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver

Feature attributes under test or enabled for setup: field_projections, freeze

Representative diagnostic markers: //~^ ERROR: could not resolve fields of `<Struct as Trait>::Assoc`; //~^ ERROR: could not resolve fields of `<<T as Trait>::Assoc as Special>::Assoc`
