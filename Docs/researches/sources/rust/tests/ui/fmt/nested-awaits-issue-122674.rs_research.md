# Research: sources/rust/tests/ui/fmt/nested-awaits-issue-122674.rs

## Purpose
This UI test targets Rust formatting machinery in `nested-awaits-issue-122674`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: f1, should_work, inner, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; async lowering is part of the checked behavior

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/nested-awaits-issue-122674.rs`; edition coverage 2021

## Risks
main risk is accidental broadening or weakening of the regression assertion during edits

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ edition: 2021; //@ check-pass
