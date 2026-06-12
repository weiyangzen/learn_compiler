# Research: sources/rust/tests/ui/feature-gates/feature-gated-feature-in-macro-arg.rs

## Purpose
This UI test verifies that the `feature_in_macro_arg` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main, atomic_fence

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gated-feature-in-macro-arg.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gated-feature-in-macro-arg.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR the `#[rustc_intrinsic]` attribute is used to declare intrinsics as function items; //~ ERROR: is unsafe
