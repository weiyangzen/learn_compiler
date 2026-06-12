# Research: sources/rust/tests/ui/feature-gates/feature-gate-mut-ref.rs

## Purpose
This UI test verifies that the `mut_ref` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo; functions: main; attributes: cfg(false)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-mut-ref.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-mut-ref.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (5 diagnostic marker(s))

Representative diagnostic markers: //~  ERROR [E0658]
