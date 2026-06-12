# Research: sources/rust/tests/ui/feature-gates/soft-syntax-gates-without-errors.rs

## Purpose
This UI test verifies that the `soft_syntax_gates_without_errors` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; macros: identity; attributes: cfg(false)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/soft-syntax-gates-without-errors.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/soft-syntax-gates-without-errors.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
check-pass compile success is expected; expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ check-pass

Representative diagnostic markers: //~^ WARN: `macro` is experimental; //~| WARN: unstable syntax
