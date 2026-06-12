# Research: sources/rust-clippy/clippy_lints_internal/Cargo.toml

## Purpose

`clippy_lints_internal/Cargo.toml` defines the package metadata and dependencies for Clippy's internal lint crate. This crate contains lints used to enforce Clippy's own lint-authoring conventions.

## Important APIs and Data Structures

- Package name: `clippy_lints_internal`.
- Version: `0.0.1`.
- Edition: `2024`.
- Dependencies: local `clippy_config` and `clippy_utils`, plus `itertools`, `regex`, and `rustc-semver`.
- Rust-analyzer metadata sets `rustc_private = true`.

## Control Flow

Cargo manifests do not have runtime control flow. Cargo uses this file to resolve dependencies, select edition behavior, and pass metadata to tools such as rust-analyzer.

## Dependencies

The manifest depends on sibling path crates `../clippy_config` and `../clippy_utils`, crates.io versions of `itertools`, `regex`, and `rustc-semver`, and rustc-private compiler crates referenced by the Rust sources.

## Integration Points

This crate integrates with the broader rust-clippy workspace as the home of internal development lints. The rust-analyzer metadata signals that compiler-private APIs are expected.

## Risks

Dependency version drift can affect internal lint behavior or build reproducibility. The `rustc_private` setup means the crate is tied to rustc internals and may break with compiler API changes. Edition 2024 behavior applies to all code in this crate.

## Test and Build Signals

Build signals include successful Cargo resolution of local path dependencies and external crates, rust-analyzer handling of rustc-private metadata, and compilation of internal lint sources under edition 2024.
