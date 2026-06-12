# Research: sources/rust/tests/ui/feature-gates/feature-gate-non_exhaustive_omitted_patterns_lint.rs

## Purpose
This UI test verifies that the `non_exhaustive_omitted_patterns_lint` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
enums: Foo; functions: main; attributes: deny(non_exhaustive_omitted_patterns), allow(non_exhaustive_omitted_patterns), warn(non_exhaustive_omitted_patterns)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-non_exhaustive_omitted_patterns_lint.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-non_exhaustive_omitted_patterns_lint.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Notable harness directives: //@ check-fail

Representative diagnostic markers: //~^ WARNING unknown lint: `non_exhaustive_omitted_patterns`; //~| WARNING unknown lint: `non_exhaustive_omitted_patterns`; //~^ ERROR non-exhaustive patterns: `Foo::C` not covered
