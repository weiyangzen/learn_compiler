# Research: sources/rust/tests/ui/feature-gates/feature-gate-autodiff-use.rs

## Purpose
This UI test verifies that the `autodiff` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: foo

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path

## Dependencies
imports std::autodiff::autodiff_reverse; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-autodiff-use.rs`; revision matrix nightly stable

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
target/test filters: //@[nightly] only-nightly, //@[stable] only-stable

Notable harness directives: //@ revisions: nightly stable; //@[nightly] only-nightly; //@[stable] only-stable

Feature attributes under test or enabled for setup: autodiff
