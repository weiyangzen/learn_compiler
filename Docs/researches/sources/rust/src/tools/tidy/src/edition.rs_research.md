# Research: sources/rust/src/tools/tidy/src/edition.rs

## Purpose

This tidy check ensures package manifests in the scanned tree declare Rust edition 2021 or 2024 on a separate line, while allowing virtual workspaces without package editions.

## Important APIs and Data Structures

Important API is `check`, which walks directories, filters to `Cargo.toml`, detects `[workspace]` and `[package]`, and searches for exact edition lines.

## Control Flow

For each manifest, the checker returns early unless the filename is `Cargo.toml`. It asserts the manifest is either a workspace or package, and emits an error if a package manifest lacks `edition = "2021"` or `edition = "2024"` as its own trimmed line.

## Dependencies

Dependencies are tidy diagnostics and walk helpers. It uses string scanning rather than parsing TOML, so exact line formatting matters.

## Integration Points

It integrates with repository tidy policy for crate manifests and keeps new crates on current Rust editions.

## Risks

Risks include assertion failures on unusual Cargo.toml files lacking both `[workspace]` and `[package]`, false negatives/positives due to comments or workspace-inherited edition syntax, and the exact-line requirement rejecting equivalent TOML formatting.

## Test and Build Signals

Signals are tidy errors naming manifests without accepted edition lines. Cargo builds may still work with equivalent syntax, so tidy is the policy signal.
