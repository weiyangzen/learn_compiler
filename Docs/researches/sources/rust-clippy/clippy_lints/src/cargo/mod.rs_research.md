# Research: sources/rust-clippy/clippy_lints/src/cargo/mod.rs

## Purpose

`cargo/mod.rs` declares and coordinates Clippy's Cargo.toml-oriented lints. It runs cargo metadata queries and dispatches to the focused manifest analysis modules.

## Important APIs/Data Structures

The pass type is `Cargo`, holding `allowed_duplicate_crates` and `ignore_publish` from `Conf`. Declared lints include `CARGO_COMMON_METADATA`, `LINT_GROUPS_PRIORITY`, `MULTIPLE_CRATE_VERSIONS`, `NEGATIVE_FEATURE_NAMES`, `REDUNDANT_FEATURE_NAMES`, and `WILDCARD_DEPENDENCIES`.

## Control Flow

`check_crate` always runs `lint_groups_priority::check` because it reads `Cargo.toml` directly. If any no-dependency metadata lint is enabled, it executes `MetadataCommand::new().no_deps().exec()` and dispatches to common metadata, feature-name, and wildcard-dependency checks. If `MULTIPLE_CRATE_VERSIONS` is enabled, it runs full metadata with dependencies and dispatches to `multiple_crate_versions::check`. Metadata failures are reported against each relevant lint.

## Dependencies

Dependencies include `cargo_metadata::MetadataCommand`, Clippy config, `is_lint_allowed`, `span_lint`, rustc lint pass traits, `CRATE_HIR_ID`, `DUMMY_SP`, `FxHashSet`, and sibling cargo modules.

## Integration Points

This module is the integration point between Clippy's lint pass infrastructure and Cargo metadata. It controls when potentially expensive metadata commands run based on lint levels.

## Risks

Risks include invoking Cargo metadata during linting, workspace/package selection differences, and coarse diagnostics when metadata fails. Gating by lint allowance reduces unnecessary work but still depends on Cargo being available and manifest paths being correct.

## Test/Build Signals

Build signals are successful pass registration and cargo_metadata linkage. Tests should cover enabled and allowed lint combinations, metadata command failures, config for duplicate crates and publish ignoring, and workspace manifests.
