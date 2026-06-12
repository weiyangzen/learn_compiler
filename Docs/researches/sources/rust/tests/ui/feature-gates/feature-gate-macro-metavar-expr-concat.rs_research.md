# Research: sources/rust/tests/ui/feature-gates/feature-gate-macro-metavar-expr-concat.rs

## Purpose
This UI test verifies that the `macro_metavar_expr_concat` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; macros: join

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-macro-metavar-expr-concat.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-macro-metavar-expr-concat.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR the `concat` meta-variable expression is unstable
