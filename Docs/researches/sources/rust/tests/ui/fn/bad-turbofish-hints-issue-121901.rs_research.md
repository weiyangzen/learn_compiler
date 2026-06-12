# Research: sources/rust/tests/ui/fn/bad-turbofish-hints-issue-121901.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `bad-turbofish-hints-issue-121901`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: main; types: One, Two

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/bad-turbofish-hints-issue-121901.rs`; paired stderr baseline `sources/rust/tests/ui/fn/bad-turbofish-hints-issue-121901.stderr`

## Risks
diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR: expected one of `+`, `,`, or `>`, found `)`; //~^ ERROR: unmatched angle bracket
