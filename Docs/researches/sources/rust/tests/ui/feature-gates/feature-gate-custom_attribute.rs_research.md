# Research: sources/rust/tests/ui/feature-gates/feature-gate-custom_attribute.rs

## Purpose
This UI test verifies that the `custom_attribute` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Q; functions: main

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-custom_attribute.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-custom_attribute.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (13 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR cannot find attribute `fake_attr` in this scope; //~ ERROR cannot find attribute `fake_attr` in th; //~ ERROR cannot find attribute `fake_attr` in this scop; //~ ERROR cannot find attribute `fake_attr` in; //~ ERROR cannot find attribute `fake_doc` in this scope
