# Research: sources/rust/library/compiler-builtins/crates/update-api-list/src/lib.rs

## Purpose

This library exposes the compiler-builtins workspace root for update-api-list tests and tooling.

## Important APIs/Data Structures

`WORKSPACE_ROOT` is a `LazyLock<PathBuf>` computed by taking the manifest directory's grandparent.

## Control Flow

On first access, the lazy initializer reads `CARGO_MANIFEST_DIR`, moves two parent levels up, and stores that path.

## Dependencies

Dependencies are `std::path::{Path, PathBuf}` and `std::sync::LazyLock`.

## Integration Points

Tests use this root to find `etc/function-list.txt` and to run `git ls-files` from the compiler-builtins directory.

## Risks

The calculation assumes the crate stays at `crates/update-api-list` under the workspace. Moving the crate without updating this logic breaks all consumers.

## Test/Build Signals

The signal is successful path resolution during `cargo test -p update-api-list`.
