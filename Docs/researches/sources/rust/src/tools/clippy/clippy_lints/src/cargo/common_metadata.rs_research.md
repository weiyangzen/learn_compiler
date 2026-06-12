# Research: sources/rust/src/tools/clippy/clippy_lints/src/cargo/common_metadata.rs

## Purpose
This file implements the package-metadata portion of Clippy's cargo linting. It warns when publishable packages are missing common `Cargo.toml` metadata fields.

## Important APIs/data structures
The main API is `pub(super) fn check(cx, metadata, ignore_publish)`. It iterates `cargo_metadata::Metadata.packages`. `missing_warning` emits `CARGO_COMMON_METADATA` at `DUMMY_SP`; `is_empty_str` and `is_empty_vec` normalize optional and empty metadata fields.

## Control flow
For each package, the lint runs when `publish` is absent, non-empty, or when configuration forces checking ignored packages. It then checks `description`, `license` or `license_file`, `repository`, `readme`, `keywords`, and `categories`. Each missing item produces a separate lint message naming the package and field.

## Dependencies
The file depends on `cargo_metadata`, rustc `LateContext`, `DUMMY_SP`, and Clippy diagnostics. It does not parse TOML directly; metadata has already been collected by `cargo/mod.rs`.

## Integration points
`cargo/mod.rs` calls this from `Cargo::check_crate` after `MetadataCommand::new().no_deps().exec()`, passing the `cargo_ignore_publish` configuration.

## Risks
Diagnostics use `DUMMY_SP`, so they identify the logical manifest issue but not a precise TOML location. The publish filtering must match Cargo semantics closely enough to avoid linting intentionally private packages unless configured.

## Test/build signals
Tests should create manifests with missing fields, `publish = false`, restricted publish lists, and `cargo_ignore_publish`. Build signals include compatibility with the current `cargo_metadata::Package` field types.
