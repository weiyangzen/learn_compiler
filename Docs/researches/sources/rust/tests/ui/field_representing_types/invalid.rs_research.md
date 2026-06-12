# Research: sources/rust/tests/ui/field_representing_types/invalid.rs

## Purpose
This UI test targets field-representing type behavior in `invalid`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: Struct; enums: Enum; unions: Union; traits: Trait; functions: main; attributes: feature(field_projections)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::field::field_of; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/invalid.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Znext-solver; expected diagnostics are encoded inline (8 diagnostic marker(s))

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver

Feature attributes under test or enabled for setup: field_projections

Representative diagnostic markers: //~ ERROR: unexpected end of macro invocation; //~ ERROR: no rules expected `extra`; //~ ERROR: offset_of expects dot-separated field and variant names; //~^ ERROR: `field_of!` expects dot-separated field and variant names; //~ ERROR: `field_of!` only supports a single field or a variant with a field
