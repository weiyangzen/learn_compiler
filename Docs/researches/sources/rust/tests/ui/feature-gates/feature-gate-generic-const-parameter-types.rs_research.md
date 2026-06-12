# Research: sources/rust/tests/ui/feature-gates/feature-gate-generic-const-parameter-types.rs

## Purpose
This UI test verifies that the `generic_const_parameter_types` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: MyADT; functions: main; attributes: cfg_attr(feature, feature(adt_const_params, generic_const_parameter_types)), cfg_attr(feature, expect(incomplete_features))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-generic-const-parameter-types.rs`; revision matrix normal feature

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@ [feature] check-pass; //@ revisions: normal feature
