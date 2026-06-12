# Research: sources/rust/tests/ui/fmt/indoc-issue-106408.rs

## Purpose
This UI test targets Rust formatting machinery in `indoc-issue-106408`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow

## Dependencies
extern crates format_string_proc_macro

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/indoc-issue-106408.rs`

## Risks
target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ proc-macro: format-string-proc-macro.rs; //@ check-pass
