# Research: sources/rust/tests/ui/fn/anonymous-parameters-trait-13105.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `anonymous-parameters-trait-13105`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: Foo; functions: quux, main; attributes: allow(anonymous_parameters)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/anonymous-parameters-trait-13105.rs`; edition coverage 2015

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ edition: 2015; //@ check-pass
