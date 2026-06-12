# Research: sources/rust/tests/ui/feature-gates/feature-gate-static_align.rs

## Purpose
This UI test verifies that the `static_align` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
statics: REQUIRES_ALIGNMENT, FOREIGN_STATIC

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-static_align.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-static_align.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR the `#[rustc_align_static]` attribute is an experimental feature
