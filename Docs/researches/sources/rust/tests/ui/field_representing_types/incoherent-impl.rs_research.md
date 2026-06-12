# Research: sources/rust/tests/ui/field_representing_types/incoherent-impl.rs

## Purpose
This UI test targets field-representing type behavior in `incoherent-impl`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: Player; traits: MyTrait; impls: MyTrait for field_of!(Point, x), MyTrait for field_of!(Player, pos), MyTrait for field_of!((usize, usize), 0), ForeignTrait for field_of!(Point, x), ForeignTrait for field_of!(Player, pos), ForeignTrait for field_of!((usize, usize), 0); functions: main; attributes: feature(field_projections)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
aux-build crates extern-crate.rs; extern crates extern_crate; imports std::field::field_of, extern_crate::{ForeignTrait, Point}; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/incoherent-impl.rs`; revision matrix old next

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
compile flags: -Znext-solver; auxiliary crates: extern-crate.rs; expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ revisions: old next; //@ [next] compile-flags: -Znext-solver; //@ aux-build:extern-crate.rs

Feature attributes under test or enabled for setup: field_projections

Representative diagnostic markers: //~^ ERROR: only traits defined in the current crate can be implemented for types defined outside of the crate [E0117]
