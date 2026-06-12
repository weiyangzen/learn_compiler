# Research: sources/rust/tests/ui/feature-gates/feature-gate-custom_mir.rs

## Purpose
This UI test verifies that the `core_intrinsics` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: foo, main; attributes: feature(core_intrinsics)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates core; imports core::intrinsics::mir::*; core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-custom_mir.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-custom_mir.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Feature attributes under test or enabled for setup: core_intrinsics

Representative diagnostic markers: //~ ERROR custom_mir; //~ ERROR the `#[custom_mir]` attribute is just used for the Rust test suite
