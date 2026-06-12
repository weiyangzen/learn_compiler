# Research: sources/rust/tests/ui/feature-gates/feature-gate-trivial_bounds-lint.rs

## Purpose
This UI test verifies that the `trivial_bounds_lint` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: A; functions: main; attributes: allow(unused), deny(trivial_bounds)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-trivial_bounds-lint.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
run-pass execution is expected after successful compilation

Notable harness directives: //@ run-pass
