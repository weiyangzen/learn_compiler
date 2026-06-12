# Research: sources/rust/tests/ui/feature-gates/feature-gate-fn_align.rs

## Purpose
This UI test verifies that the `fn_align` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
traits: MyTrait; functions: requires_alignment, myfun

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-fn_align.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-fn_align.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR the `#[rustc_align]` attribute is an experimental feature; //~| ERROR malformed `rustc_align` attribute input
