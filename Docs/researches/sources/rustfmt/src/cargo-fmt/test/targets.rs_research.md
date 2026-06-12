# Research: sources/rustfmt/src/cargo-fmt/test/targets.rs

## Purpose
Tests target discovery for `cargo fmt --all`, especially local path dependencies and workspace layouts.

## Important APIs/data structures
Defines `ExpTarget` expected values and uses parent `Target`, `CargoFmtStrategy`, `get_targets`, `Edition`, `Path`, and `PathBuf`.

## Control flow
Helper `assert_correct_targets_loaded` builds fixture paths under `tests/cargo-fmt/source`, calls `get_targets(&CargoFmtStrategy::All, manifest_path)`, checks target count, and asserts expected canonicalized targets exist. Nested modules cover divergent crate/dir names and workspaces with path dependencies above/below roots.

## Dependencies
Depends on cargo metadata for local test fixtures and the cargo-fmt target discovery implementation.

## Integration points
Guards recursive path-dependency discovery used by `cargo-fmt/main.rs` when `--all` is requested.

## Risks
Tests rely on fixture manifests outside this listed file set and on `cargo metadata` behavior. Canonicalization makes results filesystem-sensitive.

## Test/build signals
Passing tests show target discovery includes expected workspace members and local dependencies for the fixture projects.
