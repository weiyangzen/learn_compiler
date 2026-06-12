# Research: sources/rust/compiler/rustc_next_trait_solver/Cargo.toml

## Purpose

This manifest defines the `rustc_next_trait_solver` compiler crate. It packages the next-generation trait solver implementation and its generic support code as an edition 2024 Rust crate with optional nightly-only compiler dependencies.

## Important APIs and Data Structures

- Package identity: `name = "rustc_next_trait_solver"`, `version = "0.0.0"`, `edition = "2024"`.
- Normal dependencies include `rustc_index`, `rustc_type_ir`, `rustc_type_ir_macros`, `derive-where`, and `tracing`.
- Optional dependencies include `rustc_data_structures` and `rustc_macros`.
- Feature `default = ["nightly"]` enables the `nightly` feature set.
- Feature `nightly` pulls in optional compiler crates and enables nightly features on `rustc_index` and `rustc_type_ir`.

## Control Flow

Cargo resolves this crate with the `nightly` feature by default. In default compiler builds, optional dependencies become active and dependent crates receive nightly implementations from `rustc_index` and `rustc_type_ir`. A non-default build can disable default features and keep only the non-optional core dependencies.

## Dependencies

The manifest depends on local compiler workspace crates through relative paths under `../`. It also depends on crates.io packages `derive-where = "1.2.7"` and `tracing = "0.1"`.

## Integration Points

The crate is part of the Rust compiler workspace and is imported by compiler components that use the new trait solver or shared solver abstractions. Its feature split coordinates with `rustc_type_ir` and `rustc_index`, allowing code to compile in nightly compiler mode while preserving a smaller dependency surface when default features are disabled.

## Risks

Feature drift is the main risk. If code starts relying unconditionally on optional crates or nightly-only APIs, non-default builds can break. The tidy alphabetical comments indicate dependency and feature ordering is checked by repository tooling. Path dependency changes must stay synchronized with the compiler workspace layout.

## Test and Build Signals

Signals include `cargo check` for this crate with default features, `cargo check --no-default-features` if supported by the workspace, tidy passing for alphabetical sections, and successful downstream compiler builds that import `rustc_next_trait_solver`.
