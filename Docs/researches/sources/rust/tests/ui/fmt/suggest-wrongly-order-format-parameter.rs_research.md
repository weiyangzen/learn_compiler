# Research: sources/rust/tests/ui/fmt/suggest-wrongly-order-format-parameter.rs

## Purpose
This UI test targets Rust formatting machinery in `suggest-wrongly-order-format-parameter`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
structs: Foo; functions: main; attributes: allow(dead_code)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/suggest-wrongly-order-format-parameter.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/suggest-wrongly-order-format-parameter.stderr`; rustfix baseline `sources/rust/tests/ui/fmt/suggest-wrongly-order-format-parameter.fixed`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (6 diagnostic marker(s))

Notable harness directives: //@ run-rustfix

Representative diagnostic markers: //~^ ERROR invalid format string: expected `}`, found `#`; //~| HELP did you mean `#?`?; //~^ ERROR invalid format string: expected `}`, found `x`; //~| HELP did you mean `x?`?; //~^ ERROR invalid format string: expected `}`, found `X`; //~| HELP did you mean `X?`?
