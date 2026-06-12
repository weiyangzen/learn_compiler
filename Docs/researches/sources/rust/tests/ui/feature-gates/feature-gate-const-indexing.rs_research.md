# Research: sources/rust/tests/ui/feature-gates/feature-gate-const-indexing.rs

## Purpose
This UI test verifies that the `const_indexing` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; statics: ARR, IDX, VAL, BLUB

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-const-indexing.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
check-pass compile success is expected; build-pass compilation is expected

Notable harness directives: //@ build-pass (FIXME(62277): could be check-pass?)
