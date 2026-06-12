# Research: sources/rust/tests/ui/field_representing_types/offset.rs

## Purpose
This UI test targets field-representing type behavior in `offset`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: Struct; enums: Enum; unions: Union; functions: project_ref, main; attributes: feature(field_projections), repr(C), repr(C, i8)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them

## Dependencies
imports std::field::{Field, field_of}, std::mem::offset_of, std::ptr; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/offset.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
run-pass execution is expected after successful compilation; compile flags: -Znext-solver

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver; //@ run-pass

Feature attributes under test or enabled for setup: field_projections
