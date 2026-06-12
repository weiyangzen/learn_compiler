# Research: sources/rust/tests/ui/feature-gates/soft-feature-gate-negative_impls.rs

## Purpose
This UI test exercises the soft-gate path for `negative_impls`, checking that the parser/compiler reports unstable syntax without losing later diagnostics.

## Important APIs and Data Structures
impls: !Trait for (); functions: main; attributes: cfg(false)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/soft-feature-gate-negative_impls.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/soft-feature-gate-negative_impls.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
check-pass compile success is expected; expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ check-pass

Representative diagnostic markers: //~^ WARN negative impls are experimental; //~| WARN unstable syntax can change at any point in the future
