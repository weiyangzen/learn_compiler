# Research: sources/rust/tests/ui/feature-gates/feature-gate-rust_cold_cc.rs

## Purpose
This UI test verifies that the `rust_cold_cc` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S; traits: T; impls: T for S, S; functions: fu, mu, dmu, imu; types: TAU

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
foreign ABI blocks rust-cold

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-rust_cold_cc.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-rust_cold_cc.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (7 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR "rust-cold" ABI is experimental
