# Research: sources/rust/tests/ui/fmt/format-with-yield-point.rs

## Purpose
This UI test targets Rust formatting machinery in `format-with-yield-point`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: with_await, with_macro_call_expr, with_macro_call_stmt_semi, with_macro_call_stmt_braced, assert_send, main; macros: m

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; async lowering is part of the checked behavior

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-with-yield-point.rs`; edition coverage 2021

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ check-pass; //@ edition:2021
