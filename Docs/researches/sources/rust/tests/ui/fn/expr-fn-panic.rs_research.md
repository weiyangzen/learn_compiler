# Research: sources/rust/tests/ui/fn/expr-fn-panic.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `expr-fn-panic`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: f, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/expr-fn-panic.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
target/test filters: //@ needs-subprocess

Notable harness directives: //@ run-fail; //@ error-pattern:explicit panic; //@ needs-subprocess
