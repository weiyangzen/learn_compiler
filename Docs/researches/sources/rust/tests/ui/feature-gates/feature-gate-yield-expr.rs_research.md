# Research: sources/rust/tests/ui/feature-gates/feature-gate-yield-expr.rs

## Purpose
This UI test verifies that the `stmt_expr_attributes` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; attributes: feature(stmt_expr_attributes)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-yield-expr.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-yield-expr.stderr`; edition coverage 2024

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Notable harness directives: //@ edition: 2024

Feature attributes under test or enabled for setup: stmt_expr_attributes

Representative diagnostic markers: //~ ERROR yield syntax is experimental; //~^ ERROR yield syntax is experimental; //~^^ ERROR `yield` can only be used in `#[coroutine]` closures, or `gen` blocks; //~^^^ ERROR yield expression outside of coroutine literal
