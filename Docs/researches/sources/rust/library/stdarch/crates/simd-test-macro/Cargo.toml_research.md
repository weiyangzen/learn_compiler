# Research: sources/rust/library/stdarch/crates/simd-test-macro/Cargo.toml

## Purpose

`simd-test-macro/Cargo.toml` defines the procedural macro crate that provides `#[simd_test]` for stdarch tests.

## Important APIs/Data Structures

Important manifest data includes package name `simd-test-macro`, edition 2024, `proc-macro = true`, `test = false`, and dependencies on `proc-macro2`, `quote`, and `syn` with the `full` feature.

## Control Flow

Cargo builds this crate as a proc macro library; tests in architecture modules import the macro through `stdarch_test` infrastructure and use it to gate execution on runtime feature detection.

## Dependencies

Dependencies are the procedural macro parsing and quoting crates plus the local `src/lib.rs` implementation.

## Integration Points

It integrates with `core_arch` tests by expanding annotated functions into feature-detecting `#[test]` wrappers.

## Risks

Risks include proc-macro API version drift, `syn` feature requirements, and disabling tests for the macro crate itself hiding expansion regressions.

## Test/Build Signals

Build signals are successful proc-macro compilation and downstream test crates expanding `#[simd_test]` attributes.
