# Research: sources/rust/tests/ui/fn/dyn-fn-alignment.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `dyn-fn-alignment`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: A; impls: A; functions: f, f2, main; attributes: allow(dead_code), repr(align(256))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/dyn-fn-alignment.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass
