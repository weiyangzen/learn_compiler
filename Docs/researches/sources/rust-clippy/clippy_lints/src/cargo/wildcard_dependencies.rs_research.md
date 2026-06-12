# Research: sources/rust-clippy/clippy_lints/src/cargo/wildcard_dependencies.rs

## Purpose

`cargo/wildcard_dependencies.rs` implements `WILDCARD_DEPENDENCIES`, detecting crates.io-style dependencies declared with version requirement `*`.

## Important APIs/Data Structures

The entry point is `check(cx, metadata)`. It parses `semver::VersionReq::parse("*")` and inspects `metadata.packages[0].dependencies`.

## Control Flow

`check` iterates the root package dependencies. For each dependency with a source, it skips git sources and compares the requirement to the parsed wildcard requirement. Matches emit a `WILDCARD_DEPENDENCIES` diagnostic at `DUMMY_SP` with the dependency name.

## Dependencies

Dependencies include `cargo_metadata::Metadata`, Clippy diagnostics, rustc `LateContext`, `DUMMY_SP`, `semver`, and the parent lint constant.

## Integration Points

This module is called from `Cargo::check_crate` using no-dependency metadata. It inspects manifest dependency declarations rather than resolved graph state.

## Risks

Risks include assuming `metadata.packages[0]` is the package of interest and using coarse spans. Git dependencies are intentionally excluded because wildcard version requirements may be irrelevant there.

## Test/Build Signals

Build signals are successful semver and cargo_metadata linkage. Tests should cover `*`, non-wildcard requirements, git dependencies, path dependencies with or without source, and workspace root package selection.
