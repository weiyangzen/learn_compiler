# Research: sources/rust/tests/ui/feature-gates/bench.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `bench`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: bench, main; attributes: bench

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports bench as _

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/bench.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/bench.stderr`; edition coverage 2018

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ edition:2018

Representative diagnostic markers: //~ ERROR use of unstable library feature `test`
