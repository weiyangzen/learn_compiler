# Research: sources/rust/tests/ui/feature-gates/feature-gate-rustc-attrs.rs

## Purpose
This UI test verifies that the `decl_macro` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: f, g, main; attributes: feature(decl_macro)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-rustc-attrs.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-rustc-attrs.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (11 diagnostic marker(s))

Feature attributes under test or enabled for setup: decl_macro

Representative diagnostic markers: //~^ ERROR attributes starting with `rustc` are reserved for use by the `rustc` compiler; //~| ERROR expected attribute, found macro `rustc::unknown`; //~| NOTE not an attribute; //~^ ERROR attributes containing a segment starting with `rustc` are reserved for use by the `rustc` compiler; //~| ERROR expected attribute, found macro `unknown::rustc`; //~^ ERROR use of an internal attribute [E0658]; plus 3 more
