# Research: sources/rust/tests/ui/fmt/no-inline-literals-out-of-range.rs

## Purpose
This UI test targets Rust formatting machinery in `no-inline-literals-out-of-range`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/no-inline-literals-out-of-range.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/no-inline-literals-out-of-range.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
target/test filters: //@ only-64bit; expected diagnostics are encoded inline (5 diagnostic marker(s))

Notable harness directives: //@ only-64bit

Representative diagnostic markers: //~^ ERROR literal out of range for `i8`; //~^ ERROR literal out of range for `u8`; //~^ ERROR literal out of range for `usize`; //~^ ERROR literal out of range for `isize`; //~^ ERROR literal out of range for `i32`
