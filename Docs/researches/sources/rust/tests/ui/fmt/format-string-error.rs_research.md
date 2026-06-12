# Research: sources/rust/tests/ui/fmt/format-string-error.rs

## Purpose
This UI test targets Rust formatting machinery in `format-string-error`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-string-error.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/format-string-error.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (14 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR invalid format string: expected `}` but string was terminated; //~^ ERROR invalid format string: unmatched `}` found; //~^ ERROR invalid format string: invalid argument name `_`; //~^ ERROR invalid format string: expected `}`, found `\`; //~^ ERROR invalid format string; //~^^^ ERROR invalid format string; plus 2 more
