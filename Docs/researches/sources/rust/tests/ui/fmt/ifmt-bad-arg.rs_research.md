# Research: sources/rust/tests/ui/fmt/ifmt-bad-arg.rs

## Purpose
This UI test targets Rust formatting machinery in `ifmt-bad-arg`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/ifmt-bad-arg.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/ifmt-bad-arg.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (38 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR: 1 positional argument in format string, but no arguments were given; //~^ ERROR: invalid reference to positional argument 1 (there is 1 argument); //~^^ ERROR: argument never used; //~^ ERROR: 2 positional arguments in format string, but no arguments were given; //~^ ERROR: invalid reference to positional argument 2 (there are 2 arguments); //~^ ERROR: 3 positional arguments in format string, but there are 2 arguments; plus 23 more
