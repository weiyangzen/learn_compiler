# Research: sources/rust/tests/ui/fmt/format-args-argument-span.rs

## Purpose
This UI test targets Rust formatting machinery in `format-args-argument-span`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
structs: DisplayOnly; impls: std::fmt::Display for DisplayOnly; functions: fmt, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-args-argument-span.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/format-args-argument-span.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR: `Option<{integer}>` doesn't implement `std::fmt::Display`; //~^ ERROR: `DisplayOnly` doesn't implement `Debug`
