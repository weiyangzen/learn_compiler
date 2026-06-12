# Research: sources/rust/compiler/rustc_transmute/Cargo.toml

## Purpose
This manifest defines the `rustc_transmute` crate, which implements layout-based reasoning for safe transmutation.

## Important APIs/Data Structures
The crate uses edition 2024 and declares optional rustc-facing dependencies behind a `rustc` feature. Always-on dependencies include `rustc_data_structures`, `smallvec`, and `tracing`; tests use `itertools`.

## Control Flow
Cargo compiles the crate either as a standalone testable library or with the `rustc` feature enabled to integrate with compiler types. The feature enables optional dependencies on `rustc_abi`, `rustc_hir`, `rustc_middle`, and `rustc_span`.

## Dependencies
The optional feature split allows pure layout algorithms to be unit-tested without the full compiler context while still supporting `TyCtxt` integration in rustc builds.

## Integration Points
`rustc_transmute/src/lib.rs` exposes the rustc integration when the `rustc` feature is enabled. Tidy alphabetical markers indicate dependency ordering is repository-checked.

## Risks
Feature drift can cause tests to pass without rustc integration compiling. Optional dependency changes must stay synchronized with `cfg(feature = "rustc")` modules in source files.

## Test/Build Signals
Signals include `cargo test -p rustc_transmute` for standalone algorithms, rustc workspace builds with the `rustc` feature path, and tidy checks for manifest ordering.
