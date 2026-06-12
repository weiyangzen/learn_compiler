# Research: sources/rust/tests/ui/fmt/format-args-capture-from-pm-first-arg-macro.rs

## Purpose
This UI test targets Rust formatting machinery in `format-args-capture-from-pm-first-arg-macro`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates format_string_proc_macro

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-args-capture-from-pm-first-arg-macro.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/format-args-capture-from-pm-first-arg-macro.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
target/test filters: //@ ignore-backends: gcc; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ proc-macro: format-string-proc-macro.rs; //@ ignore-backends: gcc

Representative diagnostic markers: //~^ ERROR there is no argument named `x`
