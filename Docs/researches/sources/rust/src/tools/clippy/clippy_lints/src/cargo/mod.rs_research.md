# Research: sources/rust/src/tools/clippy/clippy_lints/src/cargo/mod.rs

## Purpose
This module declares and orchestrates Clippy's Cargo-manifest lints: common metadata, lint-group priority, duplicate crate versions, negative and redundant feature names, and wildcard dependencies.

## Important APIs/data structures
It declares the cargo lint IDs with `declare_clippy_lint!`, registers them via `impl_lint_pass!(Cargo => [...])`, and defines `Cargo { allowed_duplicate_crates, ignore_publish }`. `Cargo::new` derives those fields from `clippy_config::Conf`.

## Control flow
`LateLintPass::check_crate` first runs `lint_groups_priority::check`. It then groups lints by metadata needs. For lints that do not need dependency resolution, it skips metadata work if all relevant lints are allowed, otherwise runs `MetadataCommand::new().no_deps().exec()` and dispatches to `common_metadata`, `feature_name`, and `wildcard_dependencies`. For duplicate-version detection, it similarly runs full metadata resolution only when needed.

## Dependencies
The module depends on `cargo_metadata`, Clippy config and diagnostics, lint allow-state queries, rustc lint pass infrastructure, `FxHashSet`, and the child cargo modules.

## Integration points
This is the integration hub for all files in `src/cargo`. It connects Clippy configuration to manifest analysis and connects cargo metadata failures to each affected lint ID.

## Risks
Running cargo metadata can fail or be expensive, so the code checks allow status before invoking it. Diagnostics for metadata failures use `DUMMY_SP`. Behavior depends on the current working directory and Cargo metadata compatibility.

## Test/build signals
Tests should include allowed lint skipping, no-deps versus full dependency metadata, duplicate crate allow-list behavior, metadata failure handling, and all child lint dispatches. Build signals include successful linkage with `cargo_metadata::MetadataCommand`.
