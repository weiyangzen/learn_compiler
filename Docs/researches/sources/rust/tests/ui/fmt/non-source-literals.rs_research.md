# Research: sources/rust/tests/ui/fmt/non-source-literals.rs

## Purpose
This UI test targets Rust formatting machinery in `non-source-literals`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
structs: NonDisplay, NonDebug; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/non-source-literals.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/non-source-literals.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ forbid-output: required by this formatting parameter

Representative diagnostic markers: //~ ERROR
