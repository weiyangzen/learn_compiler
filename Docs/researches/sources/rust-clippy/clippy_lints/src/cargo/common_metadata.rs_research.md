# Research: sources/rust-clippy/clippy_lints/src/cargo/common_metadata.rs

## Purpose

`cargo/common_metadata.rs` implements the data check behind `CARGO_COMMON_METADATA`, warning when publishable packages omit common Cargo package metadata.

## Important APIs/Data Structures

The entry point is `check(cx, metadata, ignore_publish)`. Helpers are `missing_warning`, `is_empty_str`, and `is_empty_vec`. It consumes `cargo_metadata::Metadata` and package fields such as `description`, `license`, `license_file`, `repository`, `readme`, `keywords`, and `categories`.

## Control Flow

`check` iterates all packages in the metadata result. It only checks packages whose `publish` setting is absent, true-like, or a nonempty registry list, unless `ignore_publish` forces checking. Missing or empty fields emit `CARGO_COMMON_METADATA` diagnostics at `DUMMY_SP`.

## Dependencies

Dependencies include `cargo_metadata`, Clippy `span_lint`, rustc `LateContext`, `DUMMY_SP`, and the parent cargo lint constant.

## Integration Points

This module is called from `Cargo::check_crate` after `MetadataCommand::new().no_deps().exec()` succeeds. It is part of Clippy's Cargo-manifest lint family rather than a HIR expression lint.

## Risks

Risks include workspace packages with intentionally private metadata, coarse `DUMMY_SP` diagnostics, and publish semantics changing in Cargo metadata. The `ignore_publish` configuration intentionally broadens linting.

## Test/Build Signals

Build signals are successful linkage to the `cargo_metadata` crate. Tests should cover missing fields, empty strings and vectors, `publish = false`, publish registry lists, and `cargo_ignore_publish` configuration.
