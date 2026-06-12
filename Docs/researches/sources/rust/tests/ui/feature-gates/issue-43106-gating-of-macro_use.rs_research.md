# Research: sources/rust/tests/ui/feature-gates/issue-43106-gating-of-macro_use.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `issue-43106-gating-of-macro_use`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-macro_use.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-macro_use.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (12 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR arguments to `macro_use` are not allowed here; //~^ ERROR malformed; //~| WARN cannot be used on; //~| WARN previously accepted; //~^ WARN cannot be used on
