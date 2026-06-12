# Research: sources/rust/tests/ui/feature-gates/unstable-attribute-rejects-already-stable-features.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `unstable-attribute-rejects-already-stable-features`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: my_fun, main; statics: fn; attributes: feature(staged_api), rustc_const_unstable(feature = "arbitrary_enum_discriminant", issue = "42")

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/unstable-attribute-rejects-already-stable-features.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/unstable-attribute-rejects-already-stable-features.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: staged_api

Representative diagnostic markers: //~ ERROR can't mark as unstable using an already stable feature
