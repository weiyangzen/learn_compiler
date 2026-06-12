# Research: sources/rust/library/portable-simd/crates/std_float/Cargo.toml

## Purpose
Defines the `std_float` helper crate metadata, dependencies, wasm test dependencies, and feature flags for portable SIMD floating-point extension methods.

## Important APIs/Data Structures
Declares package `std_float` version `0.1.0`, edition 2021, dependency on sibling `core_simd` with default features disabled, dev-dependency on `test_helpers`, wasm-only dev-dependencies `wasm-bindgen` and `wasm-bindgen-test`, and features `default = ["as_crate"]` and `as_crate`.

## Control Flow
Cargo uses this manifest to resolve dependencies and features. Enabling `as_crate` makes `src/lib.rs` compile with nightly features and import `core_simd::simd`; disabling it supports integration in the standard library context using `core::simd`.

## Dependencies
Depends on sibling crates in the portable-simd workspace and wasm test crates for browser-target tests.

## Integration Points
Builds the crate whose `StdFloat` trait is consumed by tests such as `round.rs` and `std_float/tests/float.rs`.

## Risks
Feature defaults must stay aligned with the dual-use crate/std configuration. Dependency path or feature drift can break both standalone portable-simd testing and rust-lang/rust integration.

## Test/Build Signals
Cargo metadata validation, `cargo test -p std_float`, and wasm target tests are the primary signals. Manifest failures appear during dependency resolution before Rust compilation.
