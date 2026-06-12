# Research: sources/rust/tests/ui/fn/expr-fn.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `expr-fn`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: test_int, f, test_vec, test_generic, test_alt, test_if, and 5 more; attributes: allow(unused_braces)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/expr-fn.rs`

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass
