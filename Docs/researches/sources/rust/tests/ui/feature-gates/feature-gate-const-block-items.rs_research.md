# Research: sources/rust/tests/ui/feature-gates/feature-gate-const-block-items.rs

## Purpose
This UI test verifies that the `const_block_items` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-const-block-items.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-const-block-items.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ check-fail

Representative diagnostic markers: //~ ERROR: const block items are experimental
