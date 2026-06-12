# Research: sources/rust/tests/ui/feature-gates/feature-gate-closure_track_caller.rs

## Purpose
This UI test verifies that the `stmt_expr_attributes` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: feature(stmt_expr_attributes), feature(coroutines)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; async lowering is part of the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-closure_track_caller.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-closure_track_caller.stderr`; edition coverage 2021

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Notable harness directives: //@ edition:2021

Feature attributes under test or enabled for setup: stmt_expr_attributes, coroutines

Representative diagnostic markers: //~ ERROR `#[track_caller]` on closures
