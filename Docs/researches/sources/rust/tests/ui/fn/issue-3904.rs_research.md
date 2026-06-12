# Research: sources/rust/tests/ui/fn/issue-3904.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `issue-3904`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
structs: X; impls: X<F> where F: FnOnce(&str, &str); functions: example_err, exit, boom, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/issue-3904.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass
