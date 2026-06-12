# Research: sources/rust/tests/ui/fmt/debug-single-call.rs

## Purpose
This UI test targets Rust formatting machinery in `debug-single-call`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
structs: Foo; impls: fmt::Debug for Foo; functions: fmt, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
imports std::cell::Cell, std::{fmt, thread}; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/debug-single-call.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
run-pass execution is expected after successful compilation; target/test filters: //@ needs-threads

Notable harness directives: //@ run-pass; //@ needs-threads
