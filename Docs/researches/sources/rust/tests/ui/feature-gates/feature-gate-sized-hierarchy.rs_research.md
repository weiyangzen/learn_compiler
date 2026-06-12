# Research: sources/rust/tests/ui/feature-gates/feature-gate-sized-hierarchy.rs

## Purpose
This UI test verifies that the `extern_types` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: needs_pointeesized, needs_metasized, needs_sized, main; types: Foo; attributes: feature(extern_types), feature(sized_hierarchy)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::marker::{MetaSized, PointeeSized}; standard library APIs; foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-sized-hierarchy.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-sized-hierarchy.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Feature attributes under test or enabled for setup: extern_types, sized_hierarchy

Representative diagnostic markers: //~^ ERROR the size for values of type `str` cannot be known at compilation time; //~^ ERROR the size for values of type `main::Foo` cannot be known; //~^ ERROR the size for values of type `main::Foo` cannot be known at compilation time
