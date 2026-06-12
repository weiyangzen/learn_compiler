# Research: sources/rust-clippy/tests/workspace_test/path_dep/Cargo.toml

## Purpose
Manifest for a path dependency used to test `--no-deps`.

## Important APIs/Data Structures
Defines package `path_dep` and feature `primary_package_test`.

## Control Flow
Cargo exposes the feature so the dependent subcrate can cause or avoid linting this dependency.

## Dependencies
Depends on Cargo feature and path dependency handling.

## Integration Points
Paired with `subcrate` and `tests/workspace.rs` to assert Clippy dependency filtering.

## Risks
Feature name changes would break the cfg flags in the integration test.

## Test/Build Signals
Validated by `test_no_deps_ignores_path_deps_in_workspaces`.
