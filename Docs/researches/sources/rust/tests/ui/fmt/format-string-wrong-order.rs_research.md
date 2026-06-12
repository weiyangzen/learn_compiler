# Research: sources/rust/tests/ui/fmt/format-string-wrong-order.rs

## Purpose
This UI test targets Rust formatting machinery in `format-string-wrong-order`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-string-wrong-order.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/format-string-wrong-order.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (10 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR invalid format string: expected format parameter to occur after `:`; //~^ ERROR invalid format string: expected `}`, found `?`; //~^ ERROR invalid format string: expected alignment specifier after `:` in format string; example: `{:>?}`
