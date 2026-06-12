# Research: sources/rust/tests/ui/feature-gates/feature-gate-generic-const-args.rs

## Purpose
This UI test verifies that the `generic_const_items` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; types: const; attributes: feature(generic_const_items, min_generic_const_args)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-generic-const-args.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-generic-const-args.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: generic_const_items, min_generic_const_args, generic_const_args

Representative diagnostic markers: //~^ ERROR generic parameters may not be used in const operations; //~| HELP add `#![feature(generic_const_args)]`
