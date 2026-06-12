# Research: sources/rust/tests/ui/feature-gates/auxiliary/pub_dep.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `pub_dep`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
structs: PubType

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/auxiliary/pub_dep.rs`; serves as an auxiliary crate for sibling tests rather than a primary diagnostic case

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
standard rustc UI harness behavior applies; expected output is inferred from inline markers and companion stderr files when present
