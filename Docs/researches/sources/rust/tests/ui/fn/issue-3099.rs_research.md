# Research: sources/rust/tests/ui/fn/issue-3099.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `issue-3099`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: a, main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/issue-3099.rs`; paired stderr baseline `sources/rust/tests/ui/fn/issue-3099.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR the name `a` is defined multiple times
