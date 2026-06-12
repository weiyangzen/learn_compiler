# Research: sources/rust/tests/ui/feature-gates/gating-of-test-attrs.rs

## Purpose
This UI test covers feature-gate enforcement and unstable-language diagnostics for `gating-of-test-attrs`, usually by compiling a focused crate that should either pass under selected flags or emit stable gate diagnostics.

## Important APIs and Data Structures
structs: S; impls: S; functions: main; types: T; attributes: feature(test), test, bench

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/gating-of-test-attrs.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/gating-of-test-attrs.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (12 diagnostic marker(s))

Feature attributes under test or enabled for setup: test

Representative diagnostic markers: //~^ ERROR the `#[test]` attribute may only be used on a free function; //~^ ERROR inner macro attributes are unstable; //~| ERROR the `#[test]` attribute may only be used on a free function; //~^ ERROR the `#[bench]` attribute may only be used on a free function; //~| ERROR the `#[bench]` attribute may only be used on a free function
