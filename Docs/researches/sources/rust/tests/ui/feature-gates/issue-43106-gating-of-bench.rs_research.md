# Research: sources/rust/tests/ui/feature-gates/issue-43106-gating-of-bench.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `issue-43106-gating-of-bench`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main; attributes: feature(custom_inner_attributes)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-bench.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/issue-43106-gating-of-bench.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Feature attributes under test or enabled for setup: custom_inner_attributes

Representative diagnostic markers: //~^ ERROR `bench` attribute cannot be used at crate level
