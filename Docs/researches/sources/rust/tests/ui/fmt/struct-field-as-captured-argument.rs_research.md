# Research: sources/rust/tests/ui/fmt/struct-field-as-captured-argument.rs

## Purpose
This UI test targets Rust formatting machinery in `struct-field-as-captured-argument`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
structs: Foo; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/struct-field-as-captured-argument.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/struct-field-as-captured-argument.stderr`; rustfix baseline `sources/rust/tests/ui/fmt/struct-field-as-captured-argument.fixed`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (8 diagnostic marker(s))

Notable harness directives: //@ run-rustfix

Representative diagnostic markers: //~ ERROR invalid format string: field access isn't supported
