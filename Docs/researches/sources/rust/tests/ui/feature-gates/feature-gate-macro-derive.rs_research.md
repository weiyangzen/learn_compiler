# Research: sources/rust/tests/ui/feature-gates/feature-gate-macro-derive.rs

## Purpose
This UI test verifies that the `macro_derive` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
macros: MyDerive

## Control Flow
the test is declaration-driven; compiler parsing, name resolution, type checking, or feature checking is the main control path; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-macro-derive.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-macro-derive.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR `macro_rules!` derives are unstable
