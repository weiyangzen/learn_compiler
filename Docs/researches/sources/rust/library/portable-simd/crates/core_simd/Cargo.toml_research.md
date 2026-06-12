# Research: sources/rust/library/portable-simd/crates/core_simd/Cargo.toml

## Purpose
This manifest defines the `core_simd` crate, the main no-std portable SIMD library crate in the workspace.

## Important APIs/Data Structures
The package is named `core_simd`, version `0.1.0`, edition `2024`, licensed `MIT OR Apache-2.0`, and categorized as `hardware-support` and `no-std`. Features are `default = ["as_crate", "std"]`, `as_crate`, and `std`. Dev dependencies include workspace `proptest`, wasm dependencies for wasm32 targets, `getrandom` with `wasm_js`, local `test_helpers`, and local `std_float` with `as_crate`.

## Control Flow
Cargo uses this manifest when building and testing `core_simd`. Target-specific dev dependencies are activated for wasm32, while normal dev dependencies support examples and tests.

## Dependencies
Runtime dependencies are intentionally absent for the library surface. Dev/test dependencies provide property testing, wasm test support, random generation support on wasm, local helper utilities, and floating-point extension traits used by examples.

## Integration Points
The crate is a member of the root workspace and is the target of CI commands, wasm-pack tests, examples, and documentation generation. The `as_crate` feature lets examples and docs refer to `core_simd::simd` rather than only `core::simd`.

## Risks
Feature defaults affect whether the crate behaves as a standalone crate or as code destined for the standard library. wasm-specific dependency configuration is easy to break because `getrandom` needs explicit JS support on `wasm32-unknown-unknown`.

## Test/Build Signals
Signals include `cargo test -p core_simd`, `cargo test --examples`, wasm-pack tests under `crates/core_simd`, Clippy on all targets, and documentation builds with warnings denied.
