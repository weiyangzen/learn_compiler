# Research: sources/rust/tests/ui/fmt/fmt_debug/invalid.rs

## Purpose
This UI test targets Rust formatting machinery in `invalid`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/fmt_debug/invalid.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/fmt_debug/invalid.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Zfmt-debug=invalid-value; expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ compile-flags: -Zfmt-debug=invalid-value; //@ failure-status: 1

Representative diagnostic markers: //~? ERROR incorrect value `invalid-value` for unstable option `fmt-debug`
