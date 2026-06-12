# Research: sources/rust/tests/ui/fmt/format-args-capture-missing-variables.rs

## Purpose
This UI test targets Rust formatting machinery in `format-args-capture-missing-variables`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-args-capture-missing-variables.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/format-args-capture-missing-variables.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR: cannot find value `foo` in this scope; //~^^ ERROR: cannot find value `bar` in this scope; //~ ERROR: cannot find value `foo` in this scope; //~^ ERROR cannot find value `valueb` in this scope; //~^^ ERROR named argument never used; //~^^^ ERROR: cannot find value `foo` in this scope
