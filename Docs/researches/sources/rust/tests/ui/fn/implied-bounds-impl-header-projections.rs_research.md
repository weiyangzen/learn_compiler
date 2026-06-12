# Research: sources/rust/tests/ui/fn/implied-bounds-impl-header-projections.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `implied-bounds-impl-header-projections`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: Trait, Extend; impls: Trait for T, Extend<'a, 'b> for <&'b &'a () as Trait>::Type; functions: extend, main; types: Type

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/implied-bounds-impl-header-projections.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ check-pass; //@ known-bug: #100051
