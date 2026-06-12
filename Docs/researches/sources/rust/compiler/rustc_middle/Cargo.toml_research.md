# Research: sources/rust/compiler/rustc_middle/Cargo.toml

## Purpose

This manifest defines the `rustc_middle` compiler crate. `rustc_middle` is the central shared crate for Rust compiler middle-layer data structures: type context, HIR/MIR-facing APIs, dependency graph machinery, trait solving data, query definitions, and many cross-pass representations.

The manifest records crate metadata, Rust edition, local compiler-crate dependencies, external crates used by this layer, and the single feature flag exposed by this package.

## Important APIs and Data Structures

The file is declarative rather than Rust code, so its important "APIs" are package-level configuration items:

- `[package]`: names the crate `rustc_middle`, version `0.0.0`, edition `2024`.
- `[dependencies]`: declares the local compiler crates and third-party crates available to `rustc_middle`.
- `# tidy-alphabetical-start/end`: marks sections checked by rustc tidy tooling for dependency ordering.
- `[features] rustc_randomized_layouts = []`: exposes a feature gate for randomized layout builds.

The dependency list indicates important structural responsibilities: `rustc_hir`, `rustc_ast`, `rustc_type_ir`, `rustc_abi`, `rustc_target`, `rustc_session`, `rustc_errors`, `rustc_data_structures`, `rustc_index`, and `rustc_serialize` are all direct inputs to middle-layer APIs.

## Control Flow

Cargo reads this manifest before compiling `rustc_middle`. Dependency resolution makes local path crates and external crates available to the Rust compiler build. Feature resolution can enable `rustc_randomized_layouts`, which downstream code may check with `cfg(feature = "rustc_randomized_layouts")`.

No runtime control flow exists in this file. Its effect is build-time graph construction.

## Dependencies

The manifest depends on the surrounding compiler workspace layout: local dependencies use paths such as `../rustc_hir`, `../rustc_session`, and `../rustc_type_ir`. External dependencies include `bitflags`, `either`, `gsgdt`, `parking_lot`, `polonius-engine`, `smallvec`, `thin-vec`, and `tracing`.

## Integration Points

This file integrates `rustc_middle` with the compiler workspace build. Any crate importing `rustc_middle` gets the compiled result of this manifest. The dependency set also constrains what `rustc_middle` can reference directly; adding a new direct dependency requires updating this file and satisfying tidy rules.

## Risks

The main risk is dependency layering. `rustc_middle` is widely used, so new dependencies can increase build time, create cycles, or pull high-level crates into a low-level central crate. Alphabetical tidy markers mean dependency ordering changes can fail tidy even when compilation works. External version bumps can affect reproducibility or compiler bootstrap behavior.

## Test and Build Signals

The primary signals are `cargo check` or the rustc bootstrap build for `rustc_middle`, plus tidy checks for dependency ordering. Feature-related changes need at least one build with the feature enabled if code conditionally compiles under `rustc_randomized_layouts`.
