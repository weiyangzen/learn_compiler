# Research: sources/rust/tests/ui/fn/implied-bounds-unnorm-associated-type-3.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `implied-bounds-unnorm-associated-type-3`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: Yokeable, ZeroCopyFrom; impls: Yokeable<'a> for &'static T, ZeroCopyFrom<[T]> for &'static [T]; functions: zero_copy_from, main; types: Output

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/implied-bounds-unnorm-associated-type-3.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ check-pass
