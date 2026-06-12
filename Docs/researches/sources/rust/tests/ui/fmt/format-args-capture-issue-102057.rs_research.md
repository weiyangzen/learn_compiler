# Research: sources/rust/tests/ui/fmt/format-args-capture-issue-102057.rs

## Purpose
This UI test targets Rust formatting machinery in `format-args-capture-issue-102057`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-args-capture-issue-102057.rs`; paired stderr baseline `sources/rust/tests/ui/fmt/format-args-capture-issue-102057.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR cannot find value `a` in this scope; //~^ ERROR cannot find value `b` in this scope
