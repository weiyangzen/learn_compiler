# Research: sources/rust/tests/ui/feature-gates/allow-features-empty.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `allow-features-empty`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
functions: main; attributes: feature(lang_items), feature(unknown_stdlib_feature)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/allow-features-empty.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/allow-features-empty.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
compile flags: -Z allow_features=; expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ compile-flags: -Z allow_features=

Feature attributes under test or enabled for setup: lang_items, unknown_stdlib_feature

Representative diagnostic markers: //~ ERROR
