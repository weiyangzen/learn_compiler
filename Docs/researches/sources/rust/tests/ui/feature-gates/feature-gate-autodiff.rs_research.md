# Research: sources/rust/tests/ui/feature-gates/feature-gate-autodiff.rs

## Purpose
This UI test verifies that the `autodiff` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: foo

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-autodiff.rs`; revision matrix has_support no_support

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
target/test filters: //@[no_support] ignore-enzyme, //@[has_support] needs-enzyme

Notable harness directives: //@ revisions: has_support no_support; //@[no_support] ignore-enzyme; //@[has_support] needs-enzyme
