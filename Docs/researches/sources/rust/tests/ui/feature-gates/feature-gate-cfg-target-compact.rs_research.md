# Research: sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-compact.rs

## Purpose
This UI test verifies that the `cfg_target_compact` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo, Bar; functions: foo, main; attributes: cfg(target(os = "linux")), cfg_attr(target(os = "linux"), non_exhaustive), cfg(not(any(all(target(os = "linux")))))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-compact.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-compact.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR compact `cfg(target(..))` is experimental; //~^ ERROR compact `cfg(target(..))` is experimental and subject to change
