# Research: sources/rust/tests/ui/feature-gates/auxiliary/diagnostic-on-const.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `diagnostic-on-const`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
structs: Foo; impls: PartialEq for Foo; functions: eq

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/auxiliary/diagnostic-on-const.rs`; serves as an auxiliary crate for sibling tests rather than a primary diagnostic case

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present
