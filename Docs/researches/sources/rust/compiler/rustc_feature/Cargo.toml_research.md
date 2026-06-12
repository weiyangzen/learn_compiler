# Research: sources/rust/compiler/rustc_feature/Cargo.toml

## Purpose
This manifest defines the internal `rustc_feature` crate. The crate centralizes accepted, removed, unstable, and built-in feature metadata for the compiler and exposes it to feature-gate checking and related diagnostics.

## Important APIs and Data Structures
The manifest sets `name = "rustc_feature"`, version `0.0.0`, and edition `2024`. Dependencies are `rustc_ast`, `rustc_data_structures`, `rustc_hir`, `rustc_span`, `serde` with `derive`, and `serde_json`.

## Control Flow
There is no runtime control flow in the manifest. Cargo uses it to compile the feature metadata crate and make local rustc crates plus serialization support available.

## Dependencies
The local rustc dependencies provide symbols, AST/HIR attribute types, data structures, and span information. `serde` and `serde_json` support feature usage metrics emitted by `Features::dump_feature_usage_metrics`.

## Integration Points
The crate is consumed by compiler passes that need feature lists, feature-state query methods, built-in attribute metadata, and cfg/attribute gating information. The dependency list must stay aligned with imports in `src/lib.rs`, `src/builtin_attrs.rs`, and `src/unstable.rs`.

## Risks
Because this crate is foundational in the compiler, dependency additions can affect bootstrap layering and compile time. Removing `serde` or rustc-local crates would break exported APIs even if the manifest itself remains syntactically valid.

## Test/Build Signals
The primary signal is `cargo check` or full rustc bootstrap compilation of `rustc_feature`. The unit tests in `src/tests.rs` also require this manifest to wire the crate correctly.
