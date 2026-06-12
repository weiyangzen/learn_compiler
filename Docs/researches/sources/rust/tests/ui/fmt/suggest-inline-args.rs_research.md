# Research: sources/rust/tests/ui/fmt/suggest-inline-args.rs

## Purpose
This UI test targets Rust formatting machinery in `suggest-inline-args`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: bar, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/suggest-inline-args.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/suggest-inline-args.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (10 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR format argument must be a string literal; //~| HELP quote your inlined format argument to use as string literal; //~| HELP you might be missing a string literal to format with
