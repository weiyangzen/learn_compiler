# Research: sources/rust/tests/ui/field_representing_types/auxiliary/extern-crate.rs

## Purpose
This UI test targets field-representing type behavior in `extern-crate`, especially how the compiler models fields, projections, offsets, and invalid representations.

## Important APIs and Data Structures
structs: Point; traits: ForeignTrait

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/field_representing_types/auxiliary/extern-crate.rs`; serves as an auxiliary crate for sibling tests rather than a primary diagnostic case

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present
