# Research: sources/rust/tests/ui/feature-gates/feature-gate-cfg_ub_checks.rs

## Purpose
This UI test verifies that the `cfg_ub_checks` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: ub_checks_are_enabled

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-cfg_ub_checks.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-cfg_ub_checks.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR `cfg(ub_checks)` is experimental
